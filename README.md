# student-management-system
welcome the world of kinshuk 
check these out student-management-system

student-management-system/
├── app/                              # Core Django application
│   ├── migrations/                   # Database migrations
│   ├── static/                       # App-level CSS, JS, images, and plugins
│   ├── templates/                    # Role-based HTML templates
│   │   ├── Hod/                      # HOD/Admin views (students, staff, courses, subjects, sessions, leave, feedback)
│   │   ├── Staff/                    # Staff views (attendance, results, leave, feedback, notifications)
│   │   ├── Student/                  # Student views (attendance, results, leave, feedback, notifications)
│   │   ├── includes/                 # Shared layout partials (header, sidebar, footer, messages, charts)
│   │   ├── base.html                 # Main authenticated layout
│   │   ├── login.html                # Login page (includes first-time guest login info)
│   │   └── profile.html              # User profile update page
│   ├── EmailBackEnd.py               # Custom email + password authentication backend
│   ├── admin.py                      # Django admin registrations
│   └── models.py                     # ERP database models (CustomUser, Student, Staff, Course, etc.)
├── student_management_system/        # Project configuration & view controllers
│   ├── settings.py                   # Django settings, WhiteNoise, SQLite, AUTH_USER_MODEL
│   ├── urls.py                       # URL routing for Login, HOD, Staff, and Student portals
│   ├── views.py                      # Authentication (login/logout) & profile update views
│   ├── Hod_Views.py                  # HOD/Admin business logic
│   ├── Staff_Views.py                # Staff business logic
│   ├── Student_Views.py              # Student business logic
│   ├── wsgi.py                       # WSGI entry point (used by Gunicorn)
│   └── asgi.py                       # ASGI entry point
├── media/                            # Uploaded media files (e.g., profile pictures)
├── staticfiles/                      # Collected static assets for production serving
├── db.sqlite3                        # Pre-configured SQLite database
├── manage.py                         # Django CLI utility
├── requirements.txt                  # Python dependencies
├── build.sh                          # Deployment build script (install, collectstatic, migrate)
├── Procfile                          # Gunicorn process definition
└── SYSTEM_ARCHITECTURE.md            # Detailed MVT architecture notes
