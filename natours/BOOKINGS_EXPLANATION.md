# Bookings API Explanation (`php/bookings.php`)

## Overview
This file handles all booking-related API endpoints. It's a REST-like API that manages:
- Creating bookings
- Retrieving bookings
- Cancelling bookings
- Owner verification

---

## File Structure

```php
<?php
require 'config.php';  // Load database & auth functions

$action = $_GET['action'] ?? '';  // Get the action from URL

if ($action === 'get_my_bookings') { ... }
else if ($action === 'get_all') { ... }
else if ($action === 'create') { ... }
else if ($action === 'cancel') { ... }
else { json_response(false, 'Invalid action'); }
?>
```

---

## Endpoint: Get My Bookings

### Request
```
GET /php/bookings.php?action=get_my_bookings
Headers: Requires logged-in user session
```

### Code
```php
if ($action === 'get_my_bookings') {
    require_login();  // Verify user is logged in
    
    $user_id = get_user_id();  // Get from $_SESSION['user_id']
    $bookings = $booking->getUserBookings($user_id);  // Query database
    json_response(true, 'Bookings retrieved', $bookings);
}
```

### What It Does
1. **Checks authentication** - Only logged-in users
2. **Gets user ID** - From session variable
3. **Queries database** - Retrieves all bookings for this user
4. **Returns JSON** - With booking details

### Response Example
```json
{
    "success": true,
    "message": "Bookings retrieved",
    "data": [
        {
            "id": 1,
            "user_id": 5,
            "tour_id": 2,
            "tour_name": "The Snow Adventurer",
            "tour_date": "2025-06-15",
            "num_participants": 3,
            "price": 2991.00,
            "status": "confirmed",
            "created_at": "2025-01-20 10:30:00",
            "slug": "the-snow-adventurer"
        }
    ]
}
```

### Frontend Usage
```javascript
fetch('php/bookings.php?action=get_my_bookings')
    .then(res => res.json())
    .then(data => {
        if (data.success) {
            data.data.forEach(booking => {
                // Display each booking in table/UI
                console.log(booking.tour_name, booking.price);
            });
        }
    });
```

---

## Endpoint: Get All Bookings (Admin)

### Request
```
GET /php/bookings.php?action=get_all
Headers: Requires admin role
```

### Code
```php
else if ($action === 'get_all' && $_SERVER['REQUEST_METHOD'] === 'GET') {
    require_admin();  // Only admins can access
    
    $bookings = $booking->getAllBookings();  // Get ALL bookings
    json_response(true, 'Bookings retrieved', $bookings);
}
```

### What It Does
1. **Checks admin access** - Uses `require_admin()`
2. **Queries all bookings** - Not filtered by user
3. **Includes user & tour info** - Shows who booked what
4. **Returns JSON** - Complete booking data

### Response Example
```json
{
    "success": true,
    "message": "Bookings retrieved",
    "data": [
        {
            "id": 1,
            "user_id": 5,
            "user_name": "John Doe",
            "user_email": "john@example.com",
            "tour_id": 2,
            "tour_name": "The Snow Adventurer",
            "tour_date": "2025-06-15",
            "num_participants": 3,
            "price": 2991.00,
            "status": "confirmed"
        }
    ]
}
```

---

## Endpoint: Create Booking

### Request
```
POST /php/bookings.php?action=create
Content-Type: application/x-www-form-urlencoded
Body:
    tour_id=2
    tour_date=2025-06-15
    num_participants=3
```

### Code
```php
else if ($action === 'create' && $_SERVER['REQUEST_METHOD'] === 'POST') {
    require_login();  // Only logged-in users can book
    
    // Prepare booking data
    $data = [
        'user_id' => get_user_id(),  // Current user
        'tour_id' => (int)($_POST['tour_id'] ?? 0),  // Cast to int
        'tour_date' => $_POST['tour_date'] ?? '',
        'num_participants' => (int)($_POST['num_participants'] ?? 0)
    ];
    
    // Create booking
    $result = $booking->createBooking($data);
    
    if ($result['success']) {
        json_response(true, 'Booking created successfully', [
            'booking_id' => $result['booking_id'],
            'total_price' => $result['total_price']
        ]);
    } else {
        json_response(false, $result['message'] ?? 'Error creating booking');
    }
}
```

### What It Does
1. **Verifies user logged in** - Uses `require_login()`
2. **Collects booking data** - From POST parameters
3. **Type casts values** - `(int)` for IDs/quantities
4. **Calls Booking class** - `createBooking()` method
5. **Handles response** - Success or error

### Backend Logic (Booking::createBooking)
```php
public function createBooking($data) {
    // 1. Get tour details to verify it exists and get price
    $tour = new Tour($this->db);
    $tourData = $tour->getTourById($data['tour_id']);
    
    if (!$tourData) {
        return ['success' => false, 'message' => 'Tour not found'];
    }
    
    // 2. Calculate total price
    $price = $tourData['price'] * $data['num_participants'];
    
    // 3. Insert booking into database
    $stmt = $this->db->prepare(
        "INSERT INTO bookings (user_id, tour_id, tour_date, num_participants, price, status) 
         VALUES (?, ?, ?, ?, ?, 'confirmed')"
    );
    
    // 4. Bind parameters (i=int, s=string, d=decimal)
    $stmt->bind_param(
        "iisid",
        $data['user_id'],
        $data['tour_id'],
        $data['tour_date'],
        $data['num_participants'],
        $price
    );
    
    // 5. Execute query
    if ($stmt->execute()) {
        return [
            'success' => true,
            'booking_id' => $this->db->getLastInsertId(),
            'total_price' => $price
        ];
    }
    
    return ['success' => false, 'message' => 'Error creating booking'];
}
```

### Frontend Usage
```javascript
const formData = new FormData();
formData.append('tour_id', 2);
formData.append('tour_date', '2025-06-15');
formData.append('num_participants', 3);

fetch('php/bookings.php?action=create', {
    method: 'POST',
    body: formData
})
.then(res => res.json())
.then(data => {
    if (data.success) {
        alert(`Booking created! Total: $${data.data.total_price}`);
        // Redirect or refresh bookings
    } else {
        alert(`Error: ${data.message}`);
    }
});
```

### Response Example
```json
{
    "success": true,
    "message": "Booking created successfully",
    "data": {
        "booking_id": 42,
        "total_price": 2991.00
    }
}
```

---

## Endpoint: Cancel Booking

### Request
```
POST /php/bookings.php?action=cancel
Body:
    booking_id=1
```

### Code
```php
else if ($action === 'cancel' && $_SERVER['REQUEST_METHOD'] === 'POST') {
    require_login();  // Must be logged in
    
    $booking_id = (int)($_POST['booking_id'] ?? 0);
    $user_id = get_user_id();
    
    // Verify ownership - check if booking belongs to this user OR user is admin
    if (!$booking->isBookingOwner($booking_id, $user_id) && get_user_role() !== 'admin') {
        json_response(false, 'Unauthorized');
    }
    
    // Cancel the booking
    if ($booking->cancelBooking($booking_id)) {
        json_response(true, 'Booking cancelled');
    } else {
        json_response(false, 'Error cancelling booking');
    }
}
```

### What It Does
1. **Gets booking ID** - From POST parameters
2. **Gets current user** - From session
3. **Verifies ownership** - Only owner or admin can cancel
4. **Cancels booking** - Updates status to 'cancelled'
5. **Returns response** - Success/error message

### Ownership Check Logic
```php
public function isBookingOwner($booking_id, $user_id) {
    $booking = $this->getBookingById($booking_id);
    
    if (!$booking) {
        return false;  // Booking doesn't exist
    }
    
    return $booking['user_id'] == $user_id;  // Loose comparison
}
```

### Backend Cancellation
```php
public function cancelBooking($booking_id) {
    $status = 'cancelled';
    $stmt = $this->db->prepare("UPDATE bookings SET status = ? WHERE id = ?");
    $stmt->bind_param("si", $status, $booking_id);
    return $stmt->execute();
}
```

### Frontend Usage
```javascript
function cancelBooking(bookingId) {
    if (!confirm('Are you sure you want to cancel this booking?')) return;
    
    const formData = new FormData();
    formData.append('booking_id', bookingId);

    fetch('php/bookings.php?action=cancel', {
        method: 'POST',
        body: formData
    })
    .then(res => res.json())
    .then(data => {
        alert(data.message);
        if (data.success) {
            loadBookings();  // Refresh bookings list
        }
    });
}
```

---

## Security Features

### 1. Authentication Check
```php
require_login();  // Prevents unauthorized access
require_admin();  // Prevents non-admins from accessing
```

### 2. Type Casting
```php
$booking_id = (int)($_POST['booking_id'] ?? 0);  // Convert to int
// Prevents: booking_id = "1 OR 1=1"
```

### 3. Prepared Statements
```php
$stmt = $this->db->prepare("UPDATE bookings SET status = ? WHERE id = ?");
$stmt->bind_param("si", $status, $booking_id);
// Prevents SQL injection
```

### 4. Ownership Verification
```php
if (!$booking->isBookingOwner($booking_id, $user_id)) {
    json_response(false, 'Unauthorized');
}
// Only owner or admin can modify
```

### 5. Session Protection
```php
session_start();
ini_set('session.cookie_httponly', 1);  // Can't be accessed by JavaScript
// Protects session from XSS attacks
```

---

## Error Handling

### Missing Required Fields
```
POST /php/bookings.php?action=create
Body: (empty or missing fields)

Response:
{
    "success": false,
    "message": "All fields required"
}
```

### Unauthorized Access
```
GET /php/bookings.php?action=get_my_bookings
(Not logged in)

Response:
{
    "success": false,
    "message": "Please log in first"
}
```

### Invalid Tour
```
POST /php/bookings.php?action=create
Body: tour_id=999  (doesn't exist)

Response:
{
    "success": false,
    "message": "Tour not found"
}
```

---

## Data Flow Diagram

```
User Interface (my-bookings.php)
        ↓
JavaScript fetch() call
        ↓
php/bookings.php (handles request)
        ↓
Auth Check (require_login/require_admin)
        ↓
Booking Class Methods
        ↓
Database Query (MySQLi prepared statement)
        ↓
Database (MySQL)
        ↓
Response generated (JSON)
        ↓
JavaScript processes response
        ↓
Display updated in UI
```

---

## Testing the API

### Using cURL (Command Line)
```bash
# Get user's bookings
curl "http://localhost/natours/php/bookings.php?action=get_my_bookings"

# Create booking
curl -X POST "http://localhost/natours/php/bookings.php?action=create" \
  -d "tour_id=2&tour_date=2025-06-15&num_participants=3"

# Cancel booking
curl -X POST "http://localhost/natours/php/bookings.php?action=cancel" \
  -d "booking_id=1"
```

### Using Browser DevTools
1. Open DevTools (F12)
2. Go to Network tab
3. Navigate to My Bookings page
4. See the API call: `bookings.php?action=get_my_bookings`
5. Click it to see request/response details

---

## Summary

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `?action=get_my_bookings` | GET | User | Get logged-in user's bookings |
| `?action=get_all` | GET | Admin | Get all bookings (admin view) |
| `?action=create` | POST | User | Create new booking |
| `?action=cancel` | POST | User/Admin | Cancel a booking |

---

End of Bookings API Explanation
