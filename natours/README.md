# Natours - Tour Booking Application

A simplified tour booking application built with **HTML, CSS, JavaScript, and PHP** with session-based authentication.

## Features

✅ **User Authentication** - Simple login/signup with session management  
✅ **Browse Tours** - View all available tours with details  
✅ **Tour Booking** - Book tours with date and participant selection  
✅ **User Profile** - Manage personal information and change password  
✅ **Reviews & Ratings** - Leave reviews for booked tours  
✅ **Admin Panel** - Manage tours and view all bookings  
✅ **Responsive Design** - Works on desktop and mobile devices  

## Project Structure

```
natours/
├── index.php                 # Homepage with tour listing
├── login.php                 # User login page
├── signup.php                # User registration page
├── tour-detail.php           # Tour details and booking
├── profile.php               # User profile management
├── my-bookings.php           # View user bookings
├── admin.php                 # Admin panel
│
├── css/
│   └── style.css             # Main stylesheet
│
├── js/
│   └── main.js               # JavaScript utilities
│
├── php/
│   ├── config.php            # Database configuration
│   ├── auth.php              # Authentication logic
│   ├── tours.php             # Tour CRUD operations
│   ├── bookings.php          # Booking management
│   ├── reviews.php           # Review management
│   ├── user.php              # User profile operations
│   └── database.sql          # Database schema
│
└── uploads/                  # User uploaded files (photos)
```

## Installation & Setup

### 1. Prerequisites
- PHP 7.4 or higher
- MySQL or MariaDB
- Local server (XAMPP, WAMP, LAMP, etc.)

### 2. Installation Steps

#### A. Setup Database
1. Open phpMyAdmin (usually at `http://localhost/phpmyadmin`)
2. Create a new database called `natours_db`
3. Import the SQL file:
   - Click on your `natours_db` database
   - Go to "Import" tab
   - Select `php/database.sql` file
   - Click "Go"

**OR** Run SQL commands directly:
```sql
CREATE DATABASE natours_db;
USE natours_db;

-- Copy all SQL from php/database.sql and paste here
```

#### B. Configure Database Connection
Edit `php/config.php` if needed:
```php
define('DB_HOST', 'localhost');    // Your database host
define('DB_USER', 'root');         // Your database user
define('DB_PASS', '');             // Your database password
define('DB_NAME', 'natours_db');   // Database name
```

#### C. Place Files in Web Root
- Copy the `natours` folder to your web server root:
  - **XAMPP**: `C:\xampp\htdocs\natours`
  - **WAMP**: `C:\wamp\www\natours`
  - **LAMP**: `/var/www/html/natours`

#### D. Create Uploads Directory
Ensure the `uploads` folder is writable:
```bash
chmod 755 uploads/
```

#### E. Start Your Server
- Start Apache/MySQL from your local server control panel
- Visit: `http://localhost/natours/` (adjust path as needed)

## Usage Guide

### 1. First-Time Setup
1. **Create Admin Account**: Sign up with any email (first signup will be manually set as admin in database)
   - Go to `http://localhost/natours/signup.php`
   - Create account

2. **Set as Admin** (Database):
   ```sql
   UPDATE users SET role = 'admin' WHERE email = 'your-admin-email@example.com';
   ```

### 2. User Features
- **Sign Up**: Create new account
- **Login**: Access your account
- **Browse Tours**: View all available tours on homepage
- **View Details**: Click on a tour to see full details
- **Book Tour**: Select date and number of participants
- **My Bookings**: View and cancel your bookings
- **Profile**: Update personal info, upload photo, change password
- **Leave Reviews**: Review tours you've booked

### 3. Admin Features
- **Manage Tours**: Add, view, and delete tours
- **View All Bookings**: See all user bookings and status
- Access via: `http://localhost/natours/admin.php`

## API Endpoints

### Authentication
- `POST php/auth.php?action=signup` - Register new user
- `POST php/auth.php?action=login` - Login user
- `GET php/auth.php?action=logout` - Logout user
- `GET php/auth.php?action=check` - Check if user is logged in

### Tours
- `GET php/tours.php?action=get_all` - Get all tours
- `GET php/tours.php?action=get_one&slug=tour-slug` - Get specific tour
- `POST php/tours.php?action=create` - Create tour (admin only)
- `POST php/tours.php?action=update` - Update tour (admin only)
- `POST php/tours.php?action=delete` - Delete tour (admin only)

### Bookings
- `GET php/bookings.php?action=get_my_bookings` - Get user's bookings
- `GET php/bookings.php?action=get_all` - Get all bookings (admin only)
- `POST php/bookings.php?action=create` - Create booking
- `POST php/bookings.php?action=cancel` - Cancel booking

### Reviews
- `POST php/reviews.php?action=create` - Create review
- `GET php/reviews.php?action=get_tour_reviews&tour_id=id` - Get tour reviews
- `POST php/reviews.php?action=delete` - Delete review

### User Profile
- `GET php/user.php?action=get_profile` - Get user profile
- `POST php/user.php?action=update_profile` - Update profile
- `POST php/user.php?action=change_password` - Change password
- `POST php/user.php?action=upload_photo` - Upload profile photo

## Database Schema

### Users Table
```
id, name, email, password, phone, photo, role, bio, created_at, updated_at
```

### Tours Table
```
id, name, slug, summary, description, duration, max_group_size, difficulty, 
rating, price, start_location, image_cover, images, guides, created_by, 
created_at, updated_at
```

### Bookings Table
```
id, user_id, tour_id, tour_date, num_participants, price, status, 
created_at, updated_at
```

### Reviews Table
```
id, review, rating, user_id, tour_id, created_at, updated_at
```

## User Roles

1. **User** - Can book tours, leave reviews, manage profile
2. **Admin** - Can manage tours, view all bookings, manage users
3. **Guide** - (Optional) Can be assigned to tours

## Security Features

✅ Password hashing with bcrypt  
✅ Session-based authentication  
✅ SQL injection prevention (prepared statements)  
✅ CSRF protection via POST  
✅ File upload validation  
✅ Role-based access control  

## Troubleshooting

### Database Connection Error
- Check if MySQL is running
- Verify database credentials in `php/config.php`
- Ensure `natours_db` database exists

### White Page / 500 Error
- Check PHP error logs
- Ensure `php/config.php` has correct database settings
- Verify uploads folder exists and is writable

### Can't Upload Profile Photo
- Check if `uploads` folder exists
- Verify folder permissions: `chmod 755 uploads/`
- Check file size (max 5MB)
- Allowed formats: JPG, JPEG, PNG, GIF

### Sessions Not Working
- Ensure PHP session handling is enabled
- Check `php.ini` for session configuration
- Verify browser allows cookies

## Default Sample Data

The database includes 4 sample tours:
1. **The Forest Hiker** - $297/person
2. **The Sea Explorer** - $497/person
3. **The Snow Adventurer** - $997/person
4. **The City Wanderer** - $1297/person

## Features to Add (Future)

- Email notifications
- Payment gateway integration (Stripe)
- Photo gallery for tours
- Advanced search and filtering
- Tour rating system
- Guide profiles and management
- Booking confirmation emails
- PDF invoice generation

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

This project is open source and available for personal and commercial use.

## Support

For issues or questions, refer to the code comments or check PHP error logs.

---

**Happy Touring! 🏔️**
