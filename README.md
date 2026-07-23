# Wayfinder Smart City Tracking System

This project now includes a secure Flask authentication backend in `backend/` and the existing map prototype at `index.html`.

## Security included

- UUID User IDs and PostgreSQL-ready persistent data models
- Unique, case-insensitive email checks plus database uniqueness constraints
- Passwords hashed with Werkzeug's `scrypt` password hash; plaintext passwords are never stored
- Server-side Flask-Login sessions with secure cookie settings
- CSRF protection on registration, sign-in, and logout forms
- Input validation for names, emails, and passwords (12-character minimum)
- Google OAuth 2.0 / OpenID Connect with verified-email checks and OAuth state validation
- Per-user relationships for saved places, trips, favourites, and preferences
- Login-protected dashboard and `/api/me` endpoint

## Setup

1. Install PostgreSQL and create a database and a least-privilege database user.
2. In a terminal, go to `backend` and create a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env`, then set a long random `SECRET_KEY`, your PostgreSQL `DATABASE_URL`, and Google OAuth values.
4. In Google Cloud Console, create an OAuth Client ID of type **Web application**. Add the exact callback URL from `GOOGLE_REDIRECT_URI` as an authorized redirect URI.
5. Start the application:

   ```powershell
   python run.py
   ```

6. Open `http://127.0.0.1:5000`.

## Production checklist

- Serve only through HTTPS and set `SESSION_COOKIE_SECURE=1`.
- Keep `.env` private and rotate secrets if exposed.
- Replace `db.create_all()` with Alembic/Flask-Migrate migrations before deployment.
- Add rate limiting, email verification, password-reset flow, security headers/CSP, audit logs, and a managed PostgreSQL backup plan.
- Move the map planner into a protected Flask route and ensure its saved-data APIs filter by `current_user.id`.
