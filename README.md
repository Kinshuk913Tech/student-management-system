# Student Management System

A Django-based ERP web application for managing students, staff, courses, subjects, attendance, results, leave requests, and feedback.

## First-Time Login (Guest)

If you are trying the app for the first time, use the guest credentials shown right below the login form (or click **Use Guest Credentials** on the login page):

- **Email:** `guest@erp.com`
- **Password:** `guest123`

## Project Structure

- `app/` - Main Django app containing models, email auth backend, templates, and static files
  - `models.py` - Database tables (`CustomUser`, `Student`, `Staff`, `Course`, `Session_Year`, `Subject`, `Attendance`, `Attendance_Report`, `StudentResult`, notifications, leave, and feedback models)
  - `EmailBackEnd.py` - Email + password login backend
  - `templates/Hod/` - HOD (Admin) dashboard and management pages
  - `templates/Staff/` - Staff pages (attendance, results, leave, feedback, notifications)
  - `templates/Student/` - Student pages (attendance, results, leave, feedback, notifications)
  - `templates/includes/` - Header, sidebar, footer, messages, and chart partials
  - `templates/login.html` - Login page with guest login details
  - `static/` - CSS, JS, images, and UI plugins
- `student_management_system/` - Django project settings, URLs, and view files
  - `settings.py` - Project settings, SQLite config, WhiteNoise, `AUTH_USER_MODEL`
  - `urls.py` - URL routes for login, HOD, Staff, and Student portals
  - `views.py` - Login, logout, and profile update logic
  - `Hod_Views.py` - HOD/Admin views
  - `Staff_Views.py` - Staff views
  - `Student_Views.py` - Student views
- `media/` - Uploaded files (such as profile photos)
- `staticfiles/` - Collected static assets
- `db.sqlite3` - SQLite database
- `manage.py` - Django CLI
- `requirements.txt` - Python dependencies (Django 6.0.3, Gunicorn, WhiteNoise, Pillow, django-active-link)
- `build.sh` & `Procfile` - Deployment scripts

## User Roles

The system uses `CustomUser` with `user_type` to separate access:

1. **HOD / Admin (`user_type = 1`)** -> `/Hod/Home`
   Manage students, staff, courses, subjects, and session years; view attendance; approve/reject leave requests; reply to feedback; send notifications.
2. **Staff (`user_type = 2`)** -> `/Staff/Home`
   Take and update attendance, upload assignment/exam results, apply for leave, send feedback, and check notifications.
3. **Student (`user_type = 3`)** -> `/Student/Home`
   View attendance and results, apply for leave, send feedback, and check notifications.

## Run Locally

1. Clone the repository and open the folder:
   ```bash
   git clone <your-repo-url>
   cd student-management-system
   ```

2. Create and activate a virtual environment:
   ```powershell
   # Windows (PowerShell)
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   ```bash
   # macOS / Linux
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run migrations (if needed) and start the server:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

5. Open `http://127.0.0.1:8000/` in your browser.

## Deployment

For hosting with `build.sh` and `Procfile`:

```bash
pip install -r requirements.txt
python manage.py collectstatic --noinput
python manage.py migrate
gunicorn student_management_system.wsgi
```
