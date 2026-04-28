# Natours Setup Checklist

## Installation Steps

### 1. Database Setup
- [ ] Open phpMyAdmin
- [ ] Create database: `natours_db`
- [ ] Import `php/database.sql` file
- [ ] Verify tables created (users, tours, bookings, reviews)

### 2. Configuration
- [ ] Check `php/config.php` settings
- [ ] Verify database credentials
- [ ] Create/verify `uploads` folder exists
- [ ] Set folder permissions: `chmod 755 uploads/`

### 3. Place Files
- [ ] Copy `natours` folder to web root (htdocs, www, html)
- [ ] Verify all files are in place
- [ ] Check file permissions if on Linux

### 4. Server Setup
- [ ] Start Apache/PHP
- [ ] Start MySQL
- [ ] Verify no errors in PHP error logs

### 5. Test Installation
- [ ] Visit `http://localhost/natours/`
- [ ] Test signup: `http://localhost/natours/signup.php`
- [ ] Test login: `http://localhost/natours/login.php`
- [ ] Browse tours on homepage

### 6. Admin Setup
- [ ] Create admin account via signup
- [ ] Run SQL to set role:
  ```sql
  UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';
  ```
- [ ] Login and verify admin panel works

### 7. Features Testing
- [ ] Test tour browsing
- [ ] Test tour details page
- [ ] Test booking functionality
- [ ] Test profile update
- [ ] Test password change
- [ ] Test review submission
- [ ] Test admin panel (tours management)

## Quick Start Commands

```bash
# Linux/Mac - Set permissions
chmod 755 uploads/
chmod 644 php/*

# Windows - Just copy to htdocs folder
# No special permissions needed
```

## Database Import (Alternative Method)

If phpMyAdmin doesn't work, use MySQL command line:

```bash
mysql -u root -p natours_db < php/database.sql
```

Then enter your MySQL password when prompted.

## Common Issues & Fixes

| Issue | Solution |
|-------|----------|
| Database connection fails | Check DB credentials in config.php |
| Photos won't upload | Verify uploads folder exists and is writable |
| Sessions not working | Check PHP session settings |
| Tours page blank | Run database import again |
| Admin panel not accessible | Update user role in database |

## File Checklist

- [ ] index.php
- [ ] login.php
- [ ] signup.php
- [ ] tour-detail.php
- [ ] profile.php
- [ ] my-bookings.php
- [ ] admin.php
- [ ] README.md
- [ ] css/style.css
- [ ] js/main.js
- [ ] php/config.php
- [ ] php/auth.php
- [ ] php/tours.php
- [ ] php/bookings.php
- [ ] php/reviews.php
- [ ] php/user.php
- [ ] php/database.sql
- [ ] uploads/ (folder)

---

Once all steps are complete, your Natours application is ready! 🚀
