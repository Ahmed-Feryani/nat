# Natours Project - Code Explanation

## Project Overview
Natours is a full-stack web application for booking adventure tours. It includes user authentication, tour management, booking system, reviews, and an admin panel.

---

## 📁 Project Structure

```
natours/
├── index.php              # Home page with tour listings
├── login.php              # User login page
├── signup.php             # User registration page
├── profile.php            # User profile management
├── my-bookings.php        # User's booking history
├── tour-detail.php        # Individual tour details
├── admin.php              # Admin dashboard
├── css/
│   └── style.css          # All styling
├── js/
│   └── main.js            # Frontend utilities
├── php/
│   ├── config.php         # Database & global setup
│   ├── auth.php           # Authentication endpoints
│   ├── bookings.php       # Booking API endpoints
│   ├── tours.php          # Tours API endpoints
│   ├── reviews.php        # Reviews API endpoints
│   ├── user.php           # User profile endpoints
│   ├── database.sql       # Database schema
│   └── classes/           # OOP classes
│       ├── Database.php
│       ├── Auth.php
│       ├── User.php
│       ├── Tour.php
│       ├── Booking.php
│       └── Review.php
└── uploads/               # User uploaded files
```

---

## 🔧 Backend Architecture

### 1. Database Connection (`php/classes/Database.php`)

```php
public function __construct() {
    $this->mysqli = new mysqli(
        $this->host,
        $this->user,
        $this->pass,
        $this->db_name
    );
}
```

**Purpose:** Establishes connection to MySQL database
- **Host:** localhost
- **User:** root (default XAMPP user)
- **Database:** natours_db
- **Includes:** Error handling with JSON responses

---

### 2. Authentication System (`php/classes/Auth.php`)

#### Signup Method
```php
public function signup($name, $email, $password, $confirmPassword)
```
- **Validates:** All fields required, password ≥6 characters, valid email
- **Checks:** Email doesn't already exist
- **Hashes:** Password using bcrypt
- **Stores:** User in database with 'user' role

#### Login Method
```php
public function login($email, $password)
```
- **Validates:** Email and password provided
- **Retrieves:** User from database by email
- **Verifies:** Password using `password_verify()`
- **Creates:** Session variables for logged-in user
- **Returns:** Success with redirect URL

#### Session Management
```php
$_SESSION['user_id'] = $user['id'];
$_SESSION['user_name'] = $user['name'];
$_SESSION['user_email'] = $user['email'];
$_SESSION['user_role'] = $user['role'];
```

---

### 3. User Management (`php/classes/User.php`)

**Key Methods:**

| Method | Purpose |
|--------|---------|
| `getProfileById($user_id)` | Fetch user profile data |
| `getUserByEmail($email)` | Find user by email |
| `emailExists($email)` | Check if email registered |
| `updateProfile($user_id, $data)` | Update user details |
| `updatePassword($user_id, $new_password)` | Change password |

---

### 4. Tour Management (`php/classes/Tour.php`)

**Key Methods:**

```php
getAllTours()              // Fetch all tours
getTourBySlug($slug)       // Get tour by URL slug
getTourById($tour_id)      // Get tour by ID
getTourReviews($tour_id)   // Get reviews for a tour
```

**Tour Properties:**
- Name, slug, summary, description
- Duration, max group size, difficulty (easy/medium/difficult)
- Price per person
- Start location, images
- Rating (calculated from reviews)

---

### 5. Booking System (`php/classes/Booking.php`)

**Booking Workflow:**

```
User selects tour → Sets date & participants → 
Creates booking → Price calculated → 
Booking confirmed → Added to database
```

**Key Methods:**

```php
getUserBookings($user_id)     // User's bookings
getAllBookings()              // Admin view all bookings
createBooking($data)          // Create new booking
cancelBooking($booking_id)    // Cancel booking
isBookingOwner($booking_id, $user_id)  // Verify ownership
```

**Booking Fields:**
- User ID, Tour ID, Tour Date
- Number of Participants
- Price (calculated as: tour_price × num_participants)
- Status: pending, confirmed, cancelled

---

### 6. Reviews System (`php/classes/Review.php`)

**Key Methods:**

```php
createReview($user_id, $tour_id, $review_text, $rating)
getTourReviews($tour_id)
deleteReview($review_id)
isReviewOwner($review_id, $user_id)
```

**Review Rules:**
- Only users with confirmed bookings can review
- Max 1 review per user per tour (UPDATE if exists)
- Rating: 1-5 stars
- Calculates tour's average rating

---

## 🌐 API Endpoints

### Authentication (`php/auth.php`)

| Action | Method | Body | Response |
|--------|--------|------|----------|
| signup | POST | name, email, password, confirmPassword | {success, message} |
| login | POST | email, password | {success, message, data} |
| logout | GET | - | Redirects & destroys session |
| check | GET | - | {success, message, data} |

### Tours (`php/tours.php`)

| Action | Method | Body | Auth |
|--------|--------|------|------|
| get_all | GET | - | None |
| get_by_slug | GET | slug | None |
| create | POST | name, description, price, ... | Admin |
| delete | POST | id | Admin |

### Bookings (`php/bookings.php`)

| Action | Method | Body | Auth |
|--------|--------|------|------|
| get_my_bookings | GET | - | User |
| get_all | GET | - | Admin |
| create | POST | tour_id, tour_date, num_participants | User |
| cancel | POST | booking_id | User/Admin |

### Reviews (`php/reviews.php`)

| Action | Method | Body | Auth |
|--------|--------|------|------|
| create | POST | tour_id, review, rating | User |
| get_tour_reviews | GET | tour_id | None |
| delete | POST | review_id | User/Admin |

### User Profile (`php/user.php`)

| Action | Method | Body | Auth |
|--------|--------|------|------|
| get_profile | GET | - | User |
| update_profile | POST | name, email, phone, bio | User |
| upload_photo | POST | photo (file) | User |
| change_password | POST | old_password, new_password | User |

---

## 💾 Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    photo VARCHAR(255),
    role ENUM('user', 'admin', 'guide') DEFAULT 'user',
    bio TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Tours Table
```sql
CREATE TABLE tours (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    summary VARCHAR(500),
    description TEXT,
    duration INT,
    max_group_size INT,
    difficulty ENUM('easy', 'medium', 'difficult'),
    rating DECIMAL(3, 2),
    price DECIMAL(10, 2) NOT NULL,
    start_location VARCHAR(255),
    image_cover VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Bookings Table
```sql
CREATE TABLE bookings (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    tour_id INT NOT NULL,
    tour_date DATE NOT NULL,
    num_participants INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    status ENUM('pending', 'confirmed', 'cancelled'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (tour_id) REFERENCES tours(id)
);
```

### Reviews Table
```sql
CREATE TABLE reviews (
    id INT PRIMARY KEY AUTO_INCREMENT,
    review TEXT NOT NULL,
    rating INT DEFAULT 5,
    user_id INT NOT NULL,
    tour_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (tour_id) REFERENCES tours(id),
    UNIQUE KEY unique_review (user_id, tour_id)
);
```

---

## 🎨 Frontend Architecture

### Key Features

#### 1. Tour Search & Filters (index.php)
```javascript
function applyFilters() {
    const searchTerm = document.getElementById('searchInput').value.toLowerCase();
    const difficulty = document.getElementById('difficultyFilter').value;
    const maxPrice = parseFloat(document.getElementById('priceFilter').value);
    
    // Filter tours based on criteria
    const filtered = allTours.filter(tour => {
        const matchesSearch = tour.name.toLowerCase().includes(searchTerm);
        const matchesDifficulty = !difficulty || tour.difficulty === difficulty;
        const matchesPrice = tour.price <= maxPrice;
        return matchesSearch && matchesDifficulty && matchesPrice;
    });
}
```

**Filters Available:**
- Search by name/location
- Difficulty level
- Maximum price
- Real-time filtering

#### 2. Authentication Flow
```
User Registration → Signup form → POST to php/auth.php?action=signup
↓
Validation (client + server) → Hash password → Store in DB
↓
Success message → Redirect to login

User Login → Login form → POST to php/auth.php?action=login
↓
Verify credentials → Create session → Set session variables
↓
Update navbar → Redirect to home
```

#### 3. Booking Process
```
1. User views tour detail
2. Selects date & number of participants
3. Submits booking form
4. Frontend calculates: price × participants
5. POST to php/bookings.php?action=create
6. Backend validates, creates booking
7. Updates bookings display
```

#### 4. Admin Dashboard (`admin.php`)
- **Tours Management:**
  - View all tours with search/filter
  - Add new tours
  - Delete tours
  
- **Bookings View:**
  - View all user bookings
  - Filter by status
  - Search by user/tour name

---

## 🔐 Security Features

### 1. Password Security
```php
// Hashing
$hashedPassword = password_hash($password, PASSWORD_BCRYPT);

// Verification
if (!password_verify($password, $user['password'])) {
    // Invalid password
}
```

### 2. Session Management
```php
session_start();
ini_set('session.cookie_httponly', 1);  // No JS access
ini_set('session.cookie_lifetime', 86400);  // 24 hours
```

### 3. Input Validation
- **Email validation:** `filter_var($email, FILTER_VALIDATE_EMAIL)`
- **Type casting:** `(int)$_POST['tour_id']`
- **Length checks:** `strlen($password) < 6`

### 4. Authorization
```php
function require_login() {
    if (!is_logged_in()) {
        json_response(false, 'Please log in first');
    }
}

function require_admin() {
    require_login();
    if (get_user_role() !== 'admin') {
        json_response(false, 'Admin access required');
    }
}
```

### 5. Database Protection
- **Prepared statements:** `$stmt = $db->prepare("SELECT * FROM users WHERE id = ?")`
- **Parameter binding:** `$stmt->bind_param("i", $user_id)`
- **Prevents SQL injection**

---

## 📱 Responsive Design

### CSS Grid Layouts

**Tours Grid (Mobile-First):**
```css
.tours-grid {
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 2rem;
}

@media (max-width: 768px) {
    .tours-grid {
        grid-template-columns: 1fr;
    }
}
```

**Search Filters:**
```css
.search-filters {
    grid-template-columns: 1fr 1fr 1fr auto;  /* Desktop */
}

@media (max-width: 768px) {
    .search-filters {
        grid-template-columns: 1fr;  /* Mobile */
    }
}
```

---

## 🚀 How to Use

### 1. Setup Database
```bash
# Import database.sql in phpMyAdmin or MySQL
mysql -u root natours_db < php/database.sql
```

### 2. Start XAMPP
- Start Apache & MySQL
- Navigate to: `http://localhost/natours/`

### 3. Create Account
- Click "Sign Up"
- Fill in details
- Account created in database

### 4. Browse & Book Tours
- View tours on home page
- Use search filters
- Click "View Details" → "Book Tour"
- Select date & participants
- Confirm booking

### 5. View Bookings
- Navigate to "My Bookings"
- See all your reservations
- Cancel if needed

### 6. Admin Functions
- Login as admin (from database)
- Access `/admin.php`
- Add/delete tours
- View all bookings

---

## 🛠️ Key Technologies

| Technology | Usage |
|-----------|-------|
| **PHP 7+** | Backend logic, OOP classes |
| **MySQL** | Data persistence |
| **Prepared Statements** | SQL injection prevention |
| **JavaScript** | Frontend interactions, filtering |
| **CSS Grid** | Responsive layouts |
| **Fetch API** | AJAX requests |
| **Bcrypt** | Password hashing |
| **Sessions** | User authentication |

---

## 📊 Data Flow Examples

### Example 1: User Registration
```
signup.php (form)
    ↓
fetch('php/auth.php?action=signup', {method: 'POST'})
    ↓
php/auth.php receives POST
    ↓
$auth->signup($name, $email, $password, $confirmPassword)
    ↓
Auth class validates & hashes
    ↓
User::emailExists() checks database
    ↓
INSERT new user into database
    ↓
json_response(true, 'Account created')
    ↓
Frontend redirects to login.php
```

### Example 2: Booking a Tour
```
tour-detail.php (booking form)
    ↓
fetch('php/bookings.php?action=create', {
    method: 'POST',
    body: {tour_id, tour_date, num_participants}
})
    ↓
php/bookings.php validates & creates booking
    ↓
Tour::getTourById() gets pricing info
    ↓
Calculate total: price × participants
    ↓
INSERT booking with status='confirmed'
    ↓
json_response(true, 'Booking created', {booking_id, total_price})
    ↓
Frontend shows confirmation & updates My Bookings
```

### Example 3: Submitting a Review
```
tour-detail.php (review form)
    ↓
fetch('php/reviews.php?action=create', {
    method: 'POST',
    body: {tour_id, review, rating}
})
    ↓
Review class checks user has confirmed booking
    ↓
INSERT or UPDATE review (ON DUPLICATE KEY UPDATE)
    ↓
Average rating recalculated & stored in tours table
    ↓
Frontend refreshes reviews display
```

---

## ✨ Features Summary

✅ **User Authentication** - Signup, Login, Logout with secure sessions
✅ **Tour Browsing** - Search, filter by difficulty & price
✅ **Booking System** - Select dates, participants, book tours
✅ **Review System** - Leave ratings for booked tours
✅ **User Profile** - View/edit profile, manage bookings
✅ **Admin Panel** - Manage tours and view all bookings
✅ **Responsive Design** - Works on desktop, tablet, mobile
✅ **Real-time Filtering** - Live search without page reload
✅ **Error Handling** - Comprehensive validation & error messages
✅ **Security** - Password hashing, prepared statements, session protection

---

## 🐛 Debugging Tips

### Enable Error Logging
In `php/config.php`:
```php
ini_set('display_errors', 0);
ini_set('log_errors', 1);
ini_set('error_log', '/path/to/error.log');
```

### Check Database Connection
Visit any PHP file and check browser console for errors.

### API Testing
Use browser DevTools → Network tab to inspect API calls.

### Session Issues
- Clear browser cookies
- Check `$_SESSION` variables in code
- Verify `session_start()` is first statement

---

End of Code Explanation
