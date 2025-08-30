# Event Management System (PHP + MySQL)

A simple web-based Event Management System built with **PHP**, **MySQL**, **HTML/CSS/JS**, designed for managing events, attendees and bookings on a local XAMPP server.

## Features
- Admin authentication (demo credentials below)
- Create, read, update and delete (CRUD) events
- Manage attendees/registrations
- Basic dashboard for quick stats
- MySQL-backed persistence with importable SQL dump
- Runs locally via XAMPP (Apache + MySQL)

> **Note:** This project is intended for learning/demo purposes. Do not reuse the sample credentials in production.

## Tech Stack
- PHP (procedural/with simple includes)
- MySQL (phpMyAdmin)
- HTML5, CSS3, JavaScript
- XAMPP (Apache + MySQL)

## Local Setup (XAMPP)
1. Install **XAMPP**.
2. Install a text editor (Notepad++, Sublime Text, VS Code, etc.).
3. Download/clone this repository and extract the folder **`Event_Management_System`**.
4. Copy the extracted folder into your XAMPP web root:
   - Windows default: `C:\xampp\htdocs\`
   - Or wherever your XAMPP is installed.
5. Start **Apache** and **MySQL** from the XAMPP Control Panel.
6. Open **phpMyAdmin**: `http://localhost/phpmyadmin`.
7. Create a database named **`event_db`**.
8. Import **`event_db.sql`** (found in `SQL/` or inside the project package).
9. Run the project: `http://localhost/Event_Management_System` (adjust the folder name if you renamed it).

### Demo Login
- **Admin user:** `admin`
- **Password:** `admin123`

## Folder Structure (truncated)
```
DBMS-EVENT-MANAGEMNT-SYSTEM-main/
├── about.php
├── book_msg.php
├── booking.php
├── footer.php
├── head.php
├── header.php
├── home.php
├── index.php
├── readme.txt
├── register_msg.php
├── registration.php
├── venue.php
├── view_art.php
└── view_event.php
```

## Screenshots
_Add screenshots or GIFs of key pages if you have them._

## Roadmap / Ideas
- Role-based access (organizer vs admin)
- Search/filter events, pagination
- Email notifications
- CSRF protection & prepared statements
- Docker-based local dev

## License
Add a license of your choice (e.g., MIT). If this source was originally from a tutorial, follow that author’s license terms.