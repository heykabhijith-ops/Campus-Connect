# Campus Connect

A unified college utility web application that brings essential campus services into one authenticated platform, so students no longer depend on scattered WhatsApp groups, notice boards and word-of-mouth.


**Tech stack:** Python (Flask) · SQLite · Jinja2 · bcrypt · HTML/CSS/JavaScript

---

## The Problem

Campuses usually handle everyday needs through informal channels:

| Need | Current situation |
|---|---|
| Lost & Found | WhatsApp forwards that get buried within hours |
| Blood requests | Messages blasted to many groups, with no tracking |
| Announcements | Physical notice boards and unreliable broadcasts |
| Cultural events | Word-of-mouth and last-minute posters |
| Buying & selling | No platform; posts get lost in random groups |
| Admin visibility | No insight into what students need |

## The Solution

One web platform where every student logs in with their **Roll ID** and can access five modules, while admins manage content and users from a dedicated panel.

## Features

- **Authentication**: registration and login with Roll ID, bcrypt password hashing, session-based access, role-based access (student / admin)
- **Lost & Found**: post as a *founder* or *requester*, with item details, location, date and an optional image
- **Blood Centre**: raise blood requests (group, units, hospital, urgency); other students can respond as donors, and requesters see their donor responses
- **Campus Feed**: admin-published announcements and cultural event updates, with optional images and event dates
- **Marketplace**: students list items to sell or exchange, with price, category, condition and photos
- **Admin Panel**: platform-wide statistics, user management (including deleting users), content oversight

## Project Structure

```
campus_connect/
├── app.py              # Flask app factory, blueprint registration
├── config.py           # App configuration
├── database.py         # SQLite connection and table creation
├── requirements.txt
├── routes/             # One Flask Blueprint per module
│   ├── auth.py
│   ├── lost_found.py
│   ├── blood_centre.py
│   ├── campus_feed.py
│   ├── marketplace.py
│   └── admin.py
├── templates/          # Jinja2 templates, one folder per module
└── static/             # CSS, JavaScript, uploaded images
```

## Database

SQLite, created automatically on first run (no setup needed). Main tables: `users`, `lost_found`, `blood_requests`, `donors`, `campus_feed`, `marketplace`.

## Getting Started

**Prerequisites:** Python 3.10+

```bash
# 1. Clone the repository
git clone https://github.com/Gopiks-cyber/campus_connect.git
cd campus_connect

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
python app.py
```

Open **http://127.0.0.1:5000** in your browser, register a student account and log in.

### Creating an admin account

On the registration page, enter the admin secret key (`ADMIN_SECRET_KEY` in `config.py`) in the secret key field to create an admin account.

### Environment variables (recommended)

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Flask session signing key |
| `ADMIN_SECRET_KEY` | Key required to register an admin |

## Security Notes

- Passwords are hashed with **bcrypt** and never stored in plain text
- Uploads are restricted to image types (`png`, `jpg`, `jpeg`, `gif`), sanitised with `secure_filename`, and capped at 16 MB
- Routes check login state and role before serving content
- Database queries use parameterised statements to prevent SQL injection

## Future Improvements

- Email or push notifications for urgent blood requests
- Search and filters across modules
- CSRF protection and rate limiting on forms
- Deployment with a production WSGI server (Gunicorn / Waitress)


