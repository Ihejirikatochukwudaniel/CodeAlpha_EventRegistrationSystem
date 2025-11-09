Event Registration System (Django)

Minimal backend to manage events and registrations.

Quick start (Windows PowerShell):

1. Create a venv and activate

    python -m venv .venv
    .\.venv\Scripts\Activate.ps1

2. Install dependencies

    pip install -r requirements.txt

3. Apply migrations and create a superuser

    python manage.py migrate
    python manage.py createsuperuser

4. Run the dev server

    python manage.py runserver

API endpoints

- POST /api/auth/token/ (username, password) -> obtain token
- GET  /api/events/ -> list events
- GET  /api/events/{id}/ -> event detail
- POST /api/events/{id}/register/ -> register for event (auth required)
- GET  /api/registrations/ -> list my registrations (auth required)
- POST /api/registrations/{id}/cancel/ -> cancel my registration (auth required)

Notes

- By default this project uses SQLite. To use PostgreSQL, set the DATABASE_URL environment variable (example: postgres://user:pass@host:port/dbname) and install required DB driver.
- Admin is available at /admin/ (use superuser credentials)
