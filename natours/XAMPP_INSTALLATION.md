# 🚀 Natours - XAMPP Complete Setup Guide

## Step 1: Verify XAMPP Installation

### Windows
1. Open XAMPP Control Panel (search for "XAMPP Control Panel" in Start Menu)
2. You should see Apache, MySQL, and other services
3. Your XAMPP folder is usually at: `C:\xampp\`

### Mac
1. Open XAMPP Control Panel
2. Your XAMPP folder is usually at: `/Applications/XAMPP/`

### Linux
1. XAMPP is usually installed at: `/opt/lampp/`

---

## Step 2: Place Project Files

### Windows (Most Common)

1. **Open File Explorer**
2. **Navigate to**: `C:\xampp\htdocs\`
3. **Paste the entire `natours` folder** here

Your path should now be:
```
C:\xampp\htdocs\natours\
```

**Verify these files exist:**
```
C:\xampp\htdocs\natours\index.php
C:\xampp\htdocs\natours\login.php
C:\xampp\htdocs\natours\signup.php
C:\xampp\htdocs\natours\css\style.css
C:\xampp\htdocs\natours\js\main.js
C:\xampp\htdocs\natours\php\config.php
C:\xampp\htdocs\natours\uploads\  (folder)
```

---

## Step 3: Start XAMPP Services

### Windows

1. **Open XAMPP Control Panel** as Administrator
2. **Click "Start" button for Apache**
   - Wait until it shows "Running" in green
3. **Click "Start" button for MySQL**
   - Wait until it shows "Running" in green

✅ You should see:
```
Apache   [Running]
MySQL    [Running]
```

### Mac/Linux

- Follow the same process in your XAMPP Control Panel

---

## Step 4: Create the Database

### Method 1: Using phpMyAdmin (Easiest) ⭐

1. **Open your browser**
2. **Go to**: `http://localhost/phpmyadmin/`
3. **You should see phpMyAdmin dashboard**

#### Import Database:
1. **Click on "New"** on the left sidebar
2. **Type in database name**: `natours_db`
3. **Click "Create"**
4. **Now click on `natours_db`** (newly created database)
5. **Go to "Import" tab** at the top
6. **Click "Choose File"**
7. **Browse to**: `C:\xampp\htdocs\natours\php\database.sql`
8. **Click "Open"**
9. **Click "Import"** button
10. ✅ You should see: **"Import has been successfully finished"**

### Method 2: Using SQL Commands

1. **In phpMyAdmin**, click on "SQL" tab at the top
2. **Paste this command:**

```sql
CREATE DATABASE natours_db;
USE natours_db;
```

3. **Click "Go"**
4. **Then import the database.sql file** (same as Method 1, steps 1-9)

### Method 3: Using Command Line

1. **Open Command Prompt** (Windows)
   - Press `Win + R`
   - Type `cmd` and press Enter

2. **Navigate to XAMPP:**
```bash
cd C:\xampp\mysql\bin
```

3. **Create database:**
```bash
mysql -u root -p

(Press Enter when it asks for password - no password by default)

CREATE DATABASE natours_db;
USE natours_db;
SOURCE C:\xampp\htdocs\natours\php\database.sql;
EXIT;
```

✅ **Verify**: Go to phpMyAdmin and check if `natours_db` appears in the left sidebar with tables like `users`, `tours`, `bookings`, `reviews`.

---

## Step 5: Configure Project

### Check Database Connection (Usually Not Needed)

The configuration is already set correctly:

**File**: `C:\xampp\htdocs\natours\php\config.php`

```php
define('DB_HOST', 'localhost');    // ✅ Correct for XAMPP
define('DB_USER', 'root');         // ✅ XAMPP default user
define('DB_PASS', '');             // ✅ XAMPP default (empty)
define('DB_NAME', 'natours_db');   // ✅ Database we created
```

**No changes needed!** Everything is pre-configured for XAMPP.

---

## Step 6: Run the Application

### Open in Browser

1. **Open any web browser** (Chrome, Firefox, Edge, etc.)
2. **Type in address bar:**
```
http://localhost/natours/
```
3. **Press Enter** ✅

You should see the **Natours homepage** with:
- Logo "🏔️ NATOURS"
- 4 featured tours listed
- Login and Sign Up buttons

---

## Step 7: Test the Application

### Create Your First Account

1. **Click "Sign Up" button**
2. **Fill in the form:**
   - Full Name: John Doe
   - Email: john@example.com
   - Password: password123
   - Confirm: password123
3. **Click "Create Account"**
4. ✅ Should say: **"Account created successfully. Please login."**

### Login

1. **Go to Login page** (http://localhost/natours/login.php)
2. **Enter your credentials:**
   - Email: john@example.com
   - Password: password123
3. **Click "Login"**
4. ✅ Redirected to homepage

### Browse Tours

1. **On homepage**, scroll down to see tour cards
2. **Click "View Details"** on any tour
3. ✅ Should show tour details, map, reviews section

### Book a Tour

1. **On tour detail page**, click **"Book Now"** button
2. **Select date and number of participants**
3. **Click "Confirm Booking"**
4. ✅ Should see: **"Tour booked successfully!"**

### View Your Bookings

1. **Click "My Bookings"** in navigation menu
2. ✅ Should show your booking

### Manage Profile

1. **Click "Profile"** in menu
2. **Update your name or email**
3. **Click "Update Profile"**
4. ✅ Should see: **"Profile updated successfully"**

---

## Step 8: Access Admin Panel (Optional)

### Make Your Account Admin

1. **Go to phpMyAdmin**: `http://localhost/phpmyadmin/`
2. **Click on `natours_db`** in left sidebar
3. **Click on `users` table**
4. **Find your account (john@example.com)**
5. **Click "Edit"** on your row
6. **Change `role` from `user` to `admin`**
7. **Click "Go"**
8. **Go back to Natours and refresh the page**
9. ✅ You should now see **"Admin"** button in navigation

### Use Admin Panel

1. **Click "Admin"** in navigation menu (http://localhost/natours/admin.php)
2. **Add New Tour:**
   - Fill in tour details
   - Click "Create Tour"
3. **View all bookings:**
   - Click "View Bookings" tab
   - See all user bookings

---

## Troubleshooting

### ❌ "Cannot connect to database"

**Solution:**
1. Check if MySQL is running (green "Running" in XAMPP)
2. Verify database `natours_db` exists in phpMyAdmin
3. Verify database.sql was imported (check for tables)

### ❌ "Page shows blank or 404"

**Solution:**
1. Check if Apache is running
2. Verify folder is in `C:\xampp\htdocs\natours\`
3. Try: `http://localhost/natours/index.php`

### ❌ "Cannot upload profile photo"

**Solution:**
1. Check if `uploads` folder exists
2. Verify folder permissions (right-click → Properties)
3. Try uploading a small image (JPG, PNG)

### ❌ "Login not working"

**Solution:**
1. Check database tables have data
2. Try with exact credentials you created
3. Check browser console (F12) for JavaScript errors

### ❌ "Bookings not saving"

**Solution:**
1. Verify you're logged in
2. Check if `bookings` table exists in database
3. Check MySQL is running

### ❌ Tours showing as empty

**Solution:**
1. Verify `tours` table has data
2. In phpMyAdmin, click `tours` table → Browse tab
3. Should show 4 sample tours
4. If empty, re-import database.sql

---

## Useful Links & Folders

| Item | Location |
|------|----------|
| **Natours Project** | `http://localhost/natours/` |
| **phpMyAdmin** | `http://localhost/phpmyadmin/` |
| **Project Files** | `C:\xampp\htdocs\natours\` |
| **Database File** | `C:\xampp\htdocs\natours\php\database.sql` |
| **Configuration** | `C:\xampp\htdocs\natours\php\config.php` |
| **MySQL** | `C:\xampp\mysql\` |
| **Apache** | `C:\xampp\apache\` |

---

## Quick Reference Checklist

- [ ] XAMPP installed
- [ ] Apache running (green in Control Panel)
- [ ] MySQL running (green in Control Panel)
- [ ] Natours folder in `C:\xampp\htdocs\natours\`
- [ ] Database `natours_db` created
- [ ] database.sql imported
- [ ] Can access `http://localhost/natours/`
- [ ] Can create account
- [ ] Can login
- [ ] Can see 4 sample tours
- [ ] Can book a tour
- [ ] Can view bookings

---

## What to Do If Stuck

**Step 1:** Check XAMPP Control Panel
- Apache running? ✅
- MySQL running? ✅

**Step 2:** Open phpMyAdmin
- Can you see `natours_db`? ✅
- Does it have tables? ✅

**Step 3:** Check error logs
- Windows: `C:\xampp\apache\logs\error.log`
- See any errors? Check what it says

**Step 4:** Check browser console
- Press F12 in browser
- Go to "Console" tab
- Any red errors? Tell me what they say

---

## Next Steps After Setup

1. **Customize tours** - Add your own tours in Admin panel
2. **Update styling** - Edit `css/style.css` for your theme
3. **Add features** - Add payment integration, email notifications, etc.
4. **Deploy** - Upload to web hosting when ready

---

## Support

If you face any issues:
1. Check the error message carefully
2. Verify XAMPP services are running
3. Check phpMyAdmin for database
4. Review the troubleshooting section above

**Happy touring! 🏔️**
