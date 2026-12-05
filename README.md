# Thai Travel Co-Pay

A travel planning API with account registration, PIN-based sign-in, province lookups, and personal itineraries.

> **Status** · Academic project · Discontinued

## Tech Stack

Python 3.11, FastAPI, SQLAlchemy, and SQLite.

## Getting Started

Use Python 3.11 and Poetry. Copy [server/.env.example](server/.env.example) to `server/.env`. From the repository root, install dependencies and initialize a **new local database**. The initialization command drops existing tables before recreating them.

```bash
cd server
poetry install
poetry run python -m app.database.init_db
poetry run fastapi dev
```

Open `http://127.0.0.1:8000/docs` for the development API reference. The [server guide](server/README.md) includes additional Poetry setup.

## Project Structure

- [server/](server/) — API, database setup, and tests.
- [server/app/routes/](server/app/routes/) — Authentication, account, province, and itinerary routes.

## API Workflow

1. Register with `POST /api/auth/register`, then sign in with `POST /api/auth/login` using an email address, phone number, or citizen ID and a password.
2. Use the refresh token with `PATCH /api/auth/pin/setup` on the first sign-in or `POST /api/auth/pin/access` on later sign-ins to get an access token.
3. Use the access token to fetch `GET /api/users/me`, look up provinces under `/api/provinces/`, or create and list plans under `/api/users/me/travels/`.
