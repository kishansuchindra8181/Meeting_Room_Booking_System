# System Design

## Architecture

```text
Browser templates/forms
        | HTTP requests
Flask routes (authentication, role checks, validation)
        | service operations
SQLite repository (parameterized SQL + transactions)
        |
SQLite database file
```

Templates render server-side. Business rules are enforced in Python, and browser form input is treated as untrusted.

## Main modules

- `app.py`: application factory, authentication, role guards, CSRF checks and role-specific routes.
- `booking.py`: time validation, availability checks, overlap prevention and booking state transitions.
- `database.py`: SQLite connection lifecycle, schema and initial room/admin setup.
- `templates/`: login, employee booking, approver, administrator and error views.
- `tests/`: requirement-mapped route and booking tests using an isolated temporary database.
- `tools/measure_metrics.py`: repeatable local benchmark for search and report routes with 1,000 bookings.

## Data model

```text
User(user_id PK, username UNIQUE, password_hash, role, active, created_at)
Room(room_id PK, name UNIQUE, capacity, details, active, created_at)
Booking(booking_id PK, user_id FK, room_id FK, starts_at, ends_at, status,
        created_at, decided_by FK NULL, decided_at NULL)
```

Indexes support room/time/status and user booking lookups. Room and user deactivation is soft deactivation so booking history remains referentially valid.

## Booking decision flow

1. Validate the signed-in role and submitted room/time/capacity.
2. Validate the local time interval and require a future start.
3. Begin an immediate SQLite transaction and verify the room is active.
4. Check Pending and Approved bookings using half-open overlap rules: `existing.starts_at < requested.ends_at` and `existing.ends_at > requested.starts_at`.
5. If there is no conflict, insert or update the Pending booking and commit. Conflicts and validation failures leave the existing booking unchanged.
6. An approver changes only Pending requests to Approved or Rejected; the decision timestamp and approver are stored.

## Security and error handling

Passwords use Werkzeug salted hashes. Sessions use HTTP-only cookies and SameSite=Lax. Every state-changing form requires a session CSRF token. SQL uses bound parameters. Role guards run server-side. Invalid input receives a concise 400 response; authorization failures receive 403; unexpected failures receive a generic 500 response while Flask logs the exception server-side.

## Traceability and quality gates

Requirements and acceptance conditions are in `SRS.md`; each FR-01 through FR-12 maps to an automated test in `TEST_PLAN.md`. The GitHub Actions workflow runs the suite on Python 3.11 and 3.13 and requires at least 85% combined coverage. Actual coverage, complexity and timing results are recorded in `METRICS.md`.