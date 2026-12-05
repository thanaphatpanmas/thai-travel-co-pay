# Thai Travel Co-Pay

A travel planning API with account registration, PIN-based sign-in, province lookups, and personal itineraries.

**Project context:** Academic project. No longer in active development.

## Tech Stack

Python, FastAPI, and SQLite.

## Getting Started

Follow the [server guide](server/README.md) for Python 3.11, Poetry, and database initialization. Configure the server using [server/.env.example](server/.env.example), then start it from the `server` directory:

```bash
poetry run fastapi dev
```

## Project Structure

- [server/](server/) — API, database setup, and tests.
- [server/app/routes/](server/app/routes/) — Authentication, user, province, and travel routes.

## API Workflow

1. Register with `POST /api/auth/register`, then sign in with `POST /api/auth/login` using an email address, phone number, or citizen ID and a password.
2. Use the refresh token with `PATCH /api/auth/pin/setup` on the first sign-in or `POST /api/auth/pin/access` on later sign-ins to get an access token.
3. Use the access token to fetch `GET /api/users/me`, manage provinces under `/api/provinces/`, or create and list plans under `/api/users/me/travels/`.
