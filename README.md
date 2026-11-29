# TutorHub — Full-Stack Tutoring Marketplace

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://tutorhub-lake.vercel.app/)
[![Frontend](https://img.shields.io/badge/Frontend-Vercel-black)](https://vercel.com/)
[![Backend](https://img.shields.io/badge/Backend-Render-46E3B7)](https://render.com/)
[![Database](https://img.shields.io/badge/Database-Neon-00E599)](https://neon.tech/)

TutorHub is a full-stack tutoring marketplace that helps students discover tutors and request tutoring sessions. Users can register as a **student**, a **tutor**, or **both**, manage role-specific profiles, and handle bookings through dedicated dashboards.

**Live application:** https://tutorhub-lake.vercel.app/  
**GitHub repository:** https://github.com/savarna7/tutorhub

The project was built as an independent portfolio project to practise full-stack application development, relational database design, authentication and authorization, application security, automated testing, and production deployment.

## Screenshots

The repository's `screenshots/` directory contains the application screenshots referenced below.

### Homepage
![TutorHub Homepage](screenshots/homepage.png)

### Tutor Discovery
![Tutor Discovery](screenshots/tutor-discovery.png)

### Student Dashboard
![Student Dashboard](screenshots/student-dashboard.png)

### Tutor Dashboard
![Tutor Dashboard](screenshots/tutor-dashboard.png)

### Profile Management
![Profile Management](screenshots/profile.png)

## Features

### Accounts and authentication
- Register as a student, tutor, or both.
- Hash passwords with bcrypt.
- Authenticate with JWTs stored in HttpOnly cookies.
- Restore the authenticated session after a page refresh.
- Protect frontend routes and backend operations.
- Display navigation and dashboard access according to account roles.
- Log out and clear the authentication session.

### Tutor discovery
- Browse tutor profiles.
- Search by tutor name, qualification, biography, or subject.
- Filter by teaching subject.
- Sort by hourly rate and teaching experience.
- Open an individual tutor profile to review their details.

### Profiles
- Update shared account information.
- Maintain student education level and learning goals.
- Maintain tutor qualification, experience, hourly rate, biography, and teaching subjects.
- Add or remove teaching subjects.
- Request an email-address change using a time-limited verification flow.

### Tutoring bookings
- Students can request sessions with tutors for subjects those tutors teach.
- Validate future session dates and supported durations (30, 60, 90, or 120 minutes).
- Calculate the booking price using the tutor's stored hourly rate.
- Tutors can confirm or reject pending requests.
- Students can cancel eligible bookings.
- Tutors can cancel confirmed bookings or mark them as completed.
- Display bookings and status filters in student and tutor dashboards.
- Enforce booking ownership and allowed status transitions on the server.
- Prevent overlapping pending or confirmed bookings for the same tutor at the database level.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, React Router, Vite |
| Styling | CSS |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Database driver | node-postgres (`pg`) |
| Authentication | bcrypt, JWT, HttpOnly cookies |
| Request protection | CSRF token validation, origin validation, rate limiting |
| Email | Resend |
| Backend tests | Vitest, Supertest |
| Frontend tests | Vitest, React Testing Library, jest-dom, user-event |
| Version control | Git, GitHub |

## Application Architecture

The production application is split across three hosted services. The browser sends same-origin `/api` requests to Vercel, and Vercel rewrites those requests to the Render API.

```mermaid
flowchart TD
    Browser[User's browser] --> Vercel[Vercel - React frontend]
    Vercel -->|/api rewrite| Render[Render - Express API]
    Render --> Neon[Neon - PostgreSQL]
    Render --> Resend[Resend - verification email]
```

### Production services

| Component | Hosting | URL / configuration |
|---|---|---|
| Frontend | Vercel | [tutorhub-lake.vercel.app](https://tutorhub-lake.vercel.app/) |
| Backend API | Render | [tutorhub-api-24wk.onrender.com](https://tutorhub-api-24wk.onrender.com/) |
| PostgreSQL | Neon | Project: `tutorhub`, production branch |
| Frontend API path | Vercel rewrite | `/api/*` forwards to the Render API |

The Vercel project uses `client/` as its root directory. Its rewrite configuration is in `client/vercel.json`. The backend is deployed separately from the frontend.

### Production health checks

- Backend: https://tutorhub-api-24wk.onrender.com/api/health
- Database connectivity: https://tutorhub-api-24wk.onrender.com/api/db-test

These endpoints are operational checks, not substitutes for application-level testing.

## Project Structure

```text
tutorhub/
├── client/
│   ├── src/
│   │   ├── components/       # Shared UI and protected routes
│   │   ├── context/          # Authentication context and provider
│   │   ├── pages/            # Home, auth, tutor, dashboard, profile pages
│   │   ├── services/         # API service modules
│   │   └── test/             # Frontend test setup
│   ├── .env.example
│   ├── vercel.json           # API proxy and SPA rewrites
│   └── package.json
├── server/
│   ├── db/
│   │   ├── schema.sql        # Canonical PostgreSQL schema
│   │   └── migrations/       # Incremental schema migrations
│   ├── src/
│   │   ├── db/               # PostgreSQL connection pool
│   │   ├── middleware/       # Authentication, origin and CSRF protection
│   │   ├── routes/           # Auth, booking, profile and tutor APIs
│   │   ├── services/         # Email service
│   │   ├── app.js
│   │   └── server.js
│   ├── tests/
│   ├── .env.example
│   └── package.json
├── screenshots/
├── PROJECT_PROGRESS.md
├── README.md
└── .gitignore
```

This is a high-level overview; individual test files and supporting configuration files are not all shown.

## Database Design

TutorHub uses PostgreSQL with seven main tables.

| Table | Responsibility |
|---|---|
| `users` | Shared account information and credentials |
| `students` | Student-specific profile data |
| `tutors` | Tutor-specific profile data |
| `subjects` | Available teaching subjects |
| `tutor_subjects` | Many-to-many tutor/subject relationship |
| `bookings` | Requested and scheduled tutoring sessions |
| `email_change_requests` | Hashed, expiring email-change verification tokens |

### Multiple-role model

A user has one shared `users` record and may have a student profile, a tutor profile, or both. Optional records in `students` and `tutors` determine the roles available to that account.

### Booking integrity

The database enforces business rules such as valid booking durations, session-time consistency, valid booking statuses, and non-negative rates.

A PostgreSQL exclusion constraint named `bookings_no_tutor_overlap`, using the `btree_gist` extension and a half-open `[)` time range, prevents overlapping pending or confirmed bookings for the same tutor. Adjacent sessions are allowed when one ends exactly as the next begins.

The canonical schema is `server/db/schema.sql`. Numbered files in `server/db/migrations/` are incremental migrations for databases created from an earlier schema. For a fresh database, use the current canonical schema; do not reapply migrations whose constraints are already present.

### Initial subject catalog

The production database currently contains these initial subjects:

- Mathematics
- Physics
- C Programming
- Data Structures and Algorithms

## Run Locally

### Prerequisites

- Node.js 24 or a compatible supported release
- npm
- PostgreSQL
- Git

### 1. Clone the repository

~~~bash
git clone https://github.com/savarna7/tutorhub.git
cd tutorhub
~~~

### 2. Create and initialize a PostgreSQL database

Create a local database named `tutorhub`, then run the canonical schema. The development machine used for this project runs its Homebrew PostgreSQL instance on port `5433`; use the port configured for your own PostgreSQL installation.

~~~sql
CREATE DATABASE tutorhub;
~~~

From the project root:

~~~bash
psql -h localhost -p 5433 -U YOUR_POSTGRES_USER -d tutorhub -v ON_ERROR_STOP=1 -f server/db/schema.sql
~~~

The schema creates the tables, relationships, indexes, extension requirements, and constraints. Make sure the database user can install or use the required `btree_gist` extension.

### 3. Configure and start the backend

~~~bash
cd server
npm ci
cp .env.example .env
~~~

Edit `server/.env` and provide your own local PostgreSQL credentials and secrets. Example values:

~~~env
PORT=5002
NODE_ENV=development

DB_HOST=localhost
DB_PORT=5433
DB_NAME=tutorhub
DB_USER=YOUR_POSTGRES_USER
DB_PASSWORD=YOUR_POSTGRES_PASSWORD

JWT_SECRET=REPLACE_WITH_A_LONG_RANDOM_SECRET

CLIENT_URL=http://localhost:5173
CLIENT_ORIGINS=http://localhost:5173

RESEND_API_KEY=YOUR_RESEND_API_KEY
EMAIL_FROM="TutorHub <onboarding@resend.dev>"
~~~

Start the API:

~~~bash
npm run dev
~~~

Local API base URL: `http://localhost:5002/api`

Health check: `http://localhost:5002/api/health`

Database check: `http://localhost:5002/api/db-test`

### 4. Configure and start the frontend

Open a second terminal from the project root:

~~~bash
cd client
npm ci
cp .env.example .env
~~~

The local frontend environment file should contain:

~~~env
VITE_API_URL=http://localhost:5002/api
~~~

Start Vite:

~~~bash
npm run dev
~~~

Local frontend URL: `http://localhost:5173`

### 5. Run automated tests and quality checks

Backend tests:

~~~bash
npm test --prefix server
~~~

Frontend tests:

~~~bash
npm test --prefix client
~~~

Frontend lint:

~~~bash
npm run lint --prefix client
~~~

Frontend production build:

~~~bash
npm run build --prefix client
~~~

Dependency audits:

~~~bash
npm audit --prefix server
npm audit --prefix client
~~~

Backend automated tests use the separate `tutorhub_test` database. Configure the test environment as documented in the server test setup. **Never point automated tests at the development or production database.**

## API Overview

All endpoints are under `/api`.

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Create an account and role profiles |
| POST | `/auth/login` | Authenticate and create a session |
| GET | `/auth/me` | Retrieve the current session |
| POST | `/auth/logout` | End the session |

### Tutors

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/tutors` | List tutors |
| GET | `/tutors/subjects` | List available subjects |
| GET | `/tutors/:tutorId` | Retrieve a tutor profile |

### Bookings

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/bookings` | Create a booking request |
| GET | `/bookings/student/:studentId` | Retrieve student bookings |
| GET | `/bookings/tutor/:tutorId` | Retrieve tutor bookings |
| PATCH | `/bookings/:bookingId/status` | Update a booking status |

### Profiles

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/profiles/me` | Retrieve the authenticated user's profile |
| PUT | `/profiles/account` | Update shared account information |
| PUT | `/profiles/student` | Update student profile information |
| PUT | `/profiles/tutor` | Update tutor profile information |
| POST | `/profiles/request-email-change` | Request an email change |
| POST | `/profiles/verify-email-change` | Verify an email change |

Protected operations require authentication. The server validates ownership and role permissions; clients must not be treated as the source of authorization decisions.

## Security

Security controls implemented in the application include:

- bcrypt password hashing.
- JWT session cookies marked HttpOnly.
- Signed, session-bound CSRF tokens for state-changing requests.
- Origin validation for unsafe HTTP methods.
- CORS allowlisting through `CLIENT_ORIGINS`.
- Rate limiting on sensitive authentication and email-verification endpoints.
- Server-side validation and role/ownership checks.
- Parameterized PostgreSQL queries.
- Database constraints for important business rules.
- Hashed, expiring email-change verification tokens.
- A separate database guard for automated backend tests.

Never commit real `.env` files, database URLs, JWT secrets, Resend keys, or other credentials. The `.env.example` files contain placeholders only.

## Testing and Verification

### Latest recorded automated checks

The latest recorded verification run before production deployment reported:

| Check | Result |
|---|---:|
| Backend automated tests | 72 passed |
| Frontend automated tests | 64 passed |
| **Total automated tests** | **136 passed** |
| Frontend lint | Passed |
| Frontend production build | Passed |
| Backend dependency audit | 0 vulnerabilities |
| Frontend dependency audit | 0 vulnerabilities |

These are recorded results from the development verification run; they are not a claim that tests were rerun on every subsequent documentation or deployment change.

### Production smoke testing

After deployment, the following were manually checked in the live application:

- Homepage loads.
- Student registration and login.
- Tutor registration and login.
- Session persistence after refresh.
- Logout.
- Tutor subject catalog loads from the production database.
- Tutor dashboard and profile.
- Tutor discovery and profile access.
- Student-to-tutor booking workflow and booking status handling.

The Render health endpoint and Neon database connectivity endpoint also returned successful responses during deployment verification.

Manual smoke testing complements, but does not replace, automated integration and browser end-to-end tests.

## Deployment Configuration

### Vercel — frontend

- Project root directory: `client`
- Framework preset: Vite
- Install command: `npm ci`
- Build command: `npm run build`
- Output directory: `dist`
- Environment variable: `VITE_API_URL=/api` for Production and Preview
- Rewrite configuration: `client/vercel.json`

The API rewrite forwards `/api/:path*` to the Render service. A second rewrite sends frontend routes to `/index.html` for React Router.

### Render — backend

- Service: `tutorhub-api`
- Root directory: `server`
- Build command: `npm ci`
- Start command: `npm start`
- Runtime environment: `NODE_ENV=production`

Production environment variables are configured in Render, not in the frontend:

- `DATABASE_URL` — Neon PostgreSQL connection string.
- `JWT_SECRET` — strong random secret.
- `RESEND_API_KEY` — Resend API key.
- `EMAIL_FROM` — configured sender identity.
- `CLIENT_URL` — production frontend URL.
- `CLIENT_ORIGINS` — exact allowed frontend origin(s).
- `PORT` — supplied by Render.

### Neon — database

The production PostgreSQL database is hosted by Neon in the Singapore region. The production branch contains the TutorHub schema and initial subject catalog.

Do not use the development database credentials in production or commit any connection string to the repository.

### Email delivery note

TutorHub uses Resend for email-change verification. The default Resend test sender has recipient restrictions. To deliver verification emails to arbitrary users, configure and verify a sending domain and update the production sender. Do not describe production email delivery as fully configured until that has been completed and tested.

## Future Improvements

- Add browser-based end-to-end tests for complete student and tutor workflows.
- Expand automated coverage for booking creation, cancellation, rejection, and completion through the UI.
- Configure and verify a production email-sending domain.
- Add production monitoring and structured error reporting.
- Review backup and recovery procedures for the production database.
- Continue improving accessibility, responsive behavior, and form feedback.
- Add further marketplace features based on user feedback.

## Author

**Savarna Mallick**  
B.Tech Computer Science and Engineering Student

- GitHub: [@savarna7](https://github.com/savarna7)
- Repository: [savarna7/tutorhub](https://github.com/savarna7/tutorhub)

---

Built as an independent full-stack learning and portfolio project.
