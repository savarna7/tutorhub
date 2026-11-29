# TutorHub — Project Progress & Handoff

**Last updated:** 29 November 2026  
**Project status:** Deployed to production; core user workflows manually smoke-tested  
**Repository:** https://github.com/savarna7/tutorhub  
**Live application:** https://tutorhub-lake.vercel.app/

This document is the handoff record for future TutorHub development. Keep it factual and update it when implementation, verification, deployment, or Git state changes.

---

## 1. Current Status at a Glance

### Production deployment

| Component | Provider | Current status |
|---|---|---|
| React frontend | Vercel | Live |
| Express API | Render | Live |
| PostgreSQL database | Neon | Connected |
| Email service | Resend | Integrated; production sender-domain verification remains a follow-up |

Production URLs:

- Frontend: https://tutorhub-lake.vercel.app/
- Backend: https://tutorhub-api-24wk.onrender.com
- Health endpoint: https://tutorhub-api-24wk.onrender.com/api/health
- Database check: https://tutorhub-api-24wk.onrender.com/api/db-test

### Latest GitHub state

- Default branch: `main`
- Latest pushed commit: `7c717df` — Configure Vercel frontend deployment
- Parent commit: `b07b5df` — Harden security and prepare production deployment
- Repository was up to date with GitHub after the deployment configuration push.
- This documentation refresh has not yet been committed.

### Latest recorded automated verification

The most recent full verification before production deployment reported:

| Check | Result |
|---|---:|
| Backend tests | 72 passed |
| Frontend tests | 64 passed |
| Total | 136 passed |
| Frontend lint | Passed |
| Frontend production build | Passed |
| Backend npm audit | 0 vulnerabilities |
| Frontend npm audit | 0 vulnerabilities |

These are the latest recorded successful local checks from the deployment preparation work. They should not be represented as tests rerun after every later change.

### Production smoke testing reported by the project owner

The live application was manually checked after deployment:

- Homepage loaded.
- Student registration and login worked.
- Tutor registration and login worked.
- Session persisted after refresh.
- Logout worked.
- Tutor subjects loaded from Neon after the production subject catalog was populated.
- Tutor dashboard and profile worked.
- Tutor discovery and tutor profile access worked.
- Student-to-tutor booking workflow was tested and reported as working.

The Render health and database endpoints both returned `success: true`; the database endpoint reported database `tutorhub`.

---

## 2. Project Overview

TutorHub is an independent full-stack tutoring marketplace. Students can discover tutors and request tutoring sessions. Tutors can manage their profiles, teaching subjects, and incoming bookings. A single account can be a student, a tutor, or both.

Primary goals:

- Build an independent full-stack portfolio project.
- Practise React frontend development and API integration.
- Design a relational PostgreSQL data model.
- Implement authentication, authorization, and secure session handling.
- Enforce marketplace business rules in the backend and database.
- Add automated tests and deploy a production application.

## 3. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, React Router, Vite |
| Styling | CSS |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Database driver | node-postgres (`pg`) |
| Password hashing | bcrypt |
| Authentication | JWT in HttpOnly cookies |
| Request security | CSRF validation, origin protection, rate limiting |
| Email | Resend |
| Backend tests | Vitest, Supertest |
| Frontend tests | Vitest, React Testing Library, jest-dom, user-event |
| Version control | Git, GitHub |
| Frontend hosting | Vercel |
| Backend hosting | Render |
| Database hosting | Neon |

---

## 4. Development Environment and Local Ports

Project directory:

`~/Desktop/tutorhub`

Development machine: MacBook Air, Apple Silicon.

Previously recorded tooling:

- Node.js: 24.20.0
- npm: 11.19.0
- Git: 2.54.0
- Homebrew PostgreSQL: 18.6

Local services:

| Service | Local URL / port |
|---|---|
| Vite frontend | `http://localhost:5173` |
| TutorHub Express API | `http://localhost:5002/api` |
| Homebrew PostgreSQL 18.6 | Port `5433` |
| Enterprise PostgreSQL 15 | Port `5432` |

Important machine-specific notes:

- TutorHub's local backend uses port **5002**. The local `server/.env.example` and `client/.env.example` reflect this.
- Port 5000 previously conflicted with AirTunes and returned HTTP 403.
- Another local Python/OQMS application used port **5001**. Do not kill or reconfigure that application as part of TutorHub work.
- The Homebrew PostgreSQL 18.6 instance used by TutorHub listens on port **5433**.
- A separate Enterprise PostgreSQL 15 instance listens on port **5432**. Do not stop, alter, or reconfigure it during ordinary TutorHub development.

Local environment files are ignored by Git. Never paste their secret values into chat or documentation.

---

## 5. Git History and Repository Safety

Repository:

`https://github.com/savarna7/tutorhub`

Branch: `main`

Recent important commits:

| Commit | Description |
|---|---|
| `72e44a4` | Add automated backend tests |
| `9608507` | Improve booking workflows, profile validation, and tests |
| `6725597` | Refactor authentication context |
| `f2412ff` | Add frontend automated tests |
| `37cd9e0` | Update project documentation and environment template |
| `b07b5df` | Harden security and prepare production deployment |
| `7c717df` | Configure Vercel frontend deployment |

The latest verified remote `main` head is `7c717df4d44ca3f3b092af13ce1eaad7050d6842`.

### Git safety rules

- Inspect `git status` before changing or staging anything.
- Preserve all local work, including uncommitted changes.
- Never use `git reset --hard`, `git clean`, or `git restore` as a routine fix.
- Never use `git add .` blindly.
- Stage only the files intended for a specific commit.
- Confirm actual `.env` files are ignored and are not tracked.
- Do not force-push.
- Verify the branch head before pushing if remote changes may have occurred.
- Do not claim a commit or push succeeded until the command output confirms it.

---

## 6. High-Level Project Structure

```text
tutorhub/
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   └── test/
│   ├── .env.example
│   ├── vercel.json
│   └── package.json
├── server/
│   ├── db/
│   │   ├── schema.sql
│   │   └── migrations/
│   ├── src/
│   │   ├── db/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── services/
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

Important frontend files include:

- `client/src/App.jsx` — application routing.
- `client/src/context/AuthContext.js` — shared authentication context.
- `client/src/context/AuthProvider.jsx` — authentication state and session lifecycle.
- `client/src/context/useAuth.js` — authentication hook.
- `client/src/components/ProtectedRoute.jsx` — route protection.
- `client/src/pages/Register.jsx` — multi-role registration.
- `client/src/pages/Tutors.jsx` — tutor discovery.
- `client/src/pages/TutorProfile.jsx` — tutor details.
- `client/src/pages/StudentDashboard.jsx` — student bookings.
- `client/src/pages/TutorDashboard.jsx` — tutor booking management.
- `client/src/pages/Profile.jsx` — profile editing.
- `client/src/services/apiConfig.js` — shared API base URL and request configuration.

Important backend files include:

- `server/src/app.js` — Express app, CORS, middleware, routes, health checks.
- `server/src/server.js` — server startup.
- `server/src/db/pool.js` — PostgreSQL connection pool and environment-aware database selection.
- `server/src/middleware/authMiddleware.js` — JWT authentication.
- `server/src/middleware/originMiddleware.js` — request-origin protection.
- Authentication, booking, tutor, and profile route modules under `server/src/routes/`.
- `server/src/services/emailService.js` — Resend integration.
- `server/db/schema.sql` — canonical schema.

---

## 7. Database Design and Integrity

Databases:

- Development: `tutorhub`
- Automated tests: `tutorhub_test`
- Production: Neon database `tutorhub`, branch `production`

The test database must remain separate from development and production. The test setup includes a database safety check.

### Tables

| Table | Purpose |
|---|---|
| `users` | Shared account identity and credentials |
| `students` | Student-specific profile |
| `tutors` | Tutor-specific profile |
| `subjects` | Available teaching subjects |
| `tutor_subjects` | Tutor-to-subject assignments |
| `bookings` | Tutoring session requests and status |
| `email_change_requests` | Email-change verification requests |

### Multi-role account model

A single user can be:

- Student only.
- Tutor only.
- Both student and tutor.

The `users` table stores shared account data. A row in `students` and/or `tutors` determines the account roles. Registration creates the shared user and role-specific records transactionally.

### Important database rules

- Tutor experience is constrained to 0–60 years.
- Tutor hourly rates cannot be negative.
- Supported booking durations are 30, 60, 90, or 120 minutes.
- Booking end time must agree with the selected duration.
- Booking status is constrained to supported states.
- Tutor biography and student learning-goal text have length constraints.
- Tutor-subject assignments use a composite relationship.
- The database uses `btree_gist` and an exclusion constraint named `bookings_no_tutor_overlap` to prevent overlapping `pending` or `confirmed` bookings for the same tutor.

The booking time range uses `[)`, which permits adjacent bookings when the first ends exactly as the next begins. This is database-level protection and must not be replaced with frontend-only availability checks.

### Schema and migrations

Canonical schema: `server/db/schema.sql`

Incremental migrations:

- `server/db/migrations/001_add_database_validation_constraints.sql`
- `server/db/migrations/002_add_profile_text_constraints.sql`

The migrations were applied to the development and test databases, and the canonical schema was updated accordingly. For a new database, use the latest canonical schema. Do not rerun non-idempotent migrations against a database that already contains their constraints.

### Production subject catalog incident and resolution

After the initial Neon production schema was created, the `subjects` table had no records. As a result, tutor registration displayed “No subjects are currently available” and disabled account creation.

Resolution:

1. Read the existing local `subjects` records.
2. Inserted the four existing subject records into the Neon production table, preserving IDs 1–4.
3. Synchronized the identity sequence so future generated IDs continue after the inserted IDs.
4. Re-tested the production registration page; subjects appeared and tutor registration succeeded.

Current initial production subjects:

| ID | Subject |
|---:|---|
| 1 | Mathematics |
| 2 | Physics |
| 3 | C Programming |
| 4 | Data Structures and Algorithms |

When adding new lookup/catalog tables in future deployments, remember to migrate or seed their required reference data as well as creating the schema.

---

## 8. Backend Functionality

### Authentication

Routes:

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `POST /api/auth/logout`

Registration supports Student, Tutor, and Both. It validates submitted subject IDs, hashes passwords with bcrypt (cost factor 12), and creates user/profile/subject records within a transaction.

Login verifies the password, derives the account roles, creates a JWT, and sets the session cookie. The JWT is stored in an HttpOnly cookie named `token`.

Session restoration returns the authenticated user's account information and roles. Logout clears the session cookie.

### Tutor discovery

Public tutor endpoints provide:

- Tutor listings.
- Individual tutor details.
- Available subjects.

The frontend supports search, subject filters, and sorting by hourly rate and experience.

### Booking routes and business rules

Booking routes support:

- Retrieving a student's own bookings.
- Retrieving a tutor's own incoming bookings.
- Creating a booking.
- Updating a booking status.

Creation requires an authenticated student profile and validates:

- Tutor and subject identifiers.
- That the tutor teaches the selected subject.
- Future session date/time with timezone information.
- Supported duration.
- The tutor's current hourly rate from the database.
- Session end time and total price.

The database exclusion constraint handles overlapping active bookings; conflict responses are returned to the client.

### Booking status transitions

| Actor | Current status | Allowed next status |
|---|---|---|
| Tutor | Pending | Confirmed or rejected |
| Tutor | Confirmed | Cancelled or completed |
| Student | Pending | Cancelled |
| Student | Confirmed | Cancelled |

The backend validates role, ownership, and the current status before updating a booking.

### Profile management

Profile routes support:

- Current profile retrieval.
- Shared account updates.
- Student profile updates.
- Tutor profile updates.
- Tutor subject assignment updates.
- Email-change request and verification.

Tutor subject assignment changes are validated and saved transactionally. Profile routes update only the authenticated user's own profile.

### Email-change verification

The email-change flow:

- Generates cryptographically secure random tokens.
- Stores token hashes rather than raw tokens.
- Uses a 30-minute expiry.
- Rejects expired, reused, malformed, or superseded tokens.
- Uses transactions/locking for verification and email reservation checks.

Resend is integrated for sending verification messages. The default `onboarding@resend.dev` sender has test-sender recipient restrictions. A verified sending domain and production sender configuration are still needed for general-purpose production email delivery.

---

## 9. Frontend Functionality

### Authentication and navigation

The authentication provider restores the current session on page load, manages the authenticated user and loading state, and exposes login, logout, and refresh operations. Protected routes enforce authentication and role access.

### Registration

Registration supports Student, Tutor, and Both. Role-specific fields are displayed dynamically. Tutor registration fetches the available subject catalog from the API and supports selecting multiple subjects.

### Tutor discovery and profile

Tutor discovery displays tutor information and supports searching, subject filtering, combined filters, and sorting. Individual tutor pages display profile and teaching information.

### Dashboards and bookings

Student and tutor dashboards display bookings, booking status counts, filters, and loading/error/empty states. Tutor actions include confirming or rejecting pending requests. The backend also supports cancellation and completion transitions according to the role and current status.

### Profile management

The profile page supports shared account fields and role-specific student/tutor fields. Tutors can update their teaching subjects. Email changes use the verification flow.

### API configuration

`client/src/services/apiConfig.js` centralizes the frontend API base URL.

- Local development: `VITE_API_URL=http://localhost:5002/api`
- Vercel production: `VITE_API_URL=/api`

The production relative path works with the Vercel rewrite in `client/vercel.json`, keeping API calls on the frontend origin in the browser.

---

## 10. Security Hardening

The deployment preparation commit `b07b5df` added production security controls.

Implemented controls:

- JWT in an HttpOnly cookie.
- HMAC-SHA256 signed double-submit CSRF token, bound to the authenticated session.
- CSRF token refresh and header validation for state-changing requests.
- Origin validation for unsafe methods.
- Exact-origin allowlisting through comma-separated `CLIENT_ORIGINS`.
- Rate limiting for sensitive registration, login, and email-verification operations.
- Fail-closed CSRF behavior when required JWT configuration is missing.
- Production Express proxy trust configuration for the Render deployment.
- Frontend helpers to read the CSRF cookie and send the required request header.
- Authentication provider behavior that preserves the user session if logout fails and refreshes CSRF state when restoring a session.
- Production database configuration requiring `DATABASE_URL`.
- Test database safety guard to prevent tests from using the development database.

Do not weaken origin or CSRF protections just to make a browser request work. Investigate cookie, origin, proxy, and environment configuration first.

---

## 11. Automated Testing and Quality Checks

### Backend tests

Frameworks: Vitest and Supertest.

Run:

~~~bash
npm test --prefix server
~~~

The test setup loads the test environment and requires the dedicated `tutorhub_test` database. Do not run automated backend tests against development or production.

Latest recorded result before production deployment: **72 tests passed**.

Coverage includes authentication, registration, profile operations, booking routes and transitions, validation, database constraints, CSRF, origin protection, and rate limiting.

### Frontend tests

Frameworks: Vitest, React Testing Library, jest-dom, and user-event.

Run:

~~~bash
npm test --prefix client
~~~

Latest recorded result before production deployment: **64 tests passed**.

Coverage includes application rendering, protected routes, login, registration, student dashboard, and tutor dashboard behavior.

### Combined test record

| Suite | Passing tests |
|---|---:|
| Backend | 72 |
| Frontend | 64 |
| **Total** | **136** |

### Other recorded checks

- Frontend lint: passed.
- Frontend production build: passed.
- Backend npm audit: zero vulnerabilities.
- Frontend npm audit: zero vulnerabilities.
- Git whitespace checks were performed during the deployment preparation workflow.

These checks describe the last recorded local verification before production deployment. Rerun them after code changes before claiming a newer result.

### Manual production smoke tests

The project owner reported successful checks of:

- Homepage loading.
- Student registration/login.
- Tutor registration/login.
- Session persistence after refresh.
- Logout.
- Tutor subject loading from Neon.
- Tutor dashboard and profile.
- Tutor discovery and tutor profile.
- Student-to-tutor booking workflow and status handling.

Health and database checks were also verified on Render.

There is not yet a dedicated automated browser E2E suite. Manual production smoke tests should not be described as automated coverage.

---

## 12. Production Deployment Details

### Vercel frontend

- Project: `tutorhub`
- Team: Savarna (Hobby)
- Root directory: `client`
- Framework: Vite
- Install command: `npm ci`
- Build command: `npm run build`
- Output directory: `dist`
- Environment variable: `VITE_API_URL=/api` (Production and Preview)
- Domain: `https://tutorhub-lake.vercel.app`

`client/vercel.json` contains two rewrites:

1. `/api/:path*` → Render API `https://tutorhub-api-24wk.onrender.com/api/:path*`
2. Other paths → `/index.html` for React Router fallback.

The Vercel project is the frontend only. Do not change it to a multi-service project that redeploys the Express backend to Vercel; the backend is hosted separately on Render.

### Render backend

- Service: `tutorhub-api`
- Repository: `savarna7/tutorhub`
- Branch: `main`
- Root directory: `server`
- Build command: `npm ci`
- Start command: `npm start`
- Region: Singapore
- Public URL: `https://tutorhub-api-24wk.onrender.com`

Production environment variables configured in Render:

- `NODE_ENV=production`
- `DATABASE_URL` — Neon pooled connection string.
- `JWT_SECRET` — generated random secret.
- `RESEND_API_KEY` — Resend API key.
- `EMAIL_FROM` — sender identity.
- `CLIENT_URL=https://tutorhub-lake.vercel.app`
- `CLIENT_ORIGINS=https://tutorhub-lake.vercel.app`
- `PORT` — supplied by Render.

Never copy secret values into Git, this document, or chat.

### Neon database

- Project: `tutorhub`
- Region: Asia Pacific 1 — Singapore
- Production branch: `production`
- Database: `tutorhub`
- Pooling: enabled
- PostgreSQL 18-compatible managed database.

The canonical schema was applied to the production branch. The four initial subject rows were inserted separately after the empty subject catalog was identified during production tutor registration testing.

### Production cookie and API routing

Vercel proxies browser requests under `/api` to Render. This is intentional: frontend requests remain same-origin from the browser's perspective, which supports the HttpOnly session cookie and JavaScript-readable CSRF cookie without requiring a cross-site cookie setup.

Render's `CLIENT_ORIGINS` must contain the exact Vercel origin (no trailing slash). If the production domain changes, update Render's `CLIENT_URL` and `CLIENT_ORIGINS`, and update the frontend/Vercel configuration as required.

### Email sending follow-up

Resend integration is implemented and configured in Render. The current default sender uses Resend's onboarding test sender. Before relying on production email-change verification for arbitrary users:

1. Verify a domain in Resend.
2. Configure the production sender address.
3. Update `EMAIL_FROM` in Render.
4. Test delivery and the complete verification link flow from the live app.

---

## 13. Remaining Work and Roadmap

TutorHub is deployed and its core production workflows have been manually smoke-tested. The next work is quality, reliability, and portfolio polish rather than initial deployment.

### Priority 1 — Production reliability

- [ ] Verify a custom email-sending domain with Resend.
- [ ] Test production email-change delivery end to end after domain verification.
- [ ] Review Render logs for unexpected production errors.
- [ ] Document database backup and recovery steps.
- [ ] Review production error reporting and monitoring.
- [ ] Revisit rate-limit storage if running multiple backend instances.

### Priority 2 — Automated end-to-end coverage

- [ ] Add browser-based E2E tests for student and tutor workflows.
- [ ] Automate tutor discovery → tutor profile → booking request.
- [ ] Automate tutor confirm/reject actions.
- [ ] Automate student/tutor cancellation and tutor completion paths.
- [ ] Cover invalid inputs, unavailable slots, and authorization boundaries.

### Priority 3 — Product and portfolio polish

- [ ] Review accessibility and keyboard navigation.
- [ ] Review responsive layouts on real mobile devices.
- [ ] Capture current production screenshots and verify README image paths.
- [ ] Add a concise architecture diagram and API documentation.
- [ ] Keep README and this progress document current.
- [ ] Keep LinkedIn and X build-in-public updates truthful and tied to completed milestones.
- [ ] Prepare an interview walkthrough of architecture, database constraints, authentication, security, tests, and deployment.

---

## 14. Handoff Instructions and Development Preferences

When continuing this project:

- Work step by step and give one clear action at a time.
- Give exact file paths and terminal commands.
- Explain code and architectural decisions without repeating basic HTML/CSS/JS unnecessarily.
- Inspect existing code before proposing replacements.
- Preserve local files, uncommitted work, and unrelated applications.
- Ask for command output before assuming an operation succeeded.
- Check Git status before staging or committing.
- Stage only intended files; never blindly run `git add .`.
- Do not use destructive Git commands without explicit approval.
- Keep actual environment files and secrets out of source control.
- Use `tutorhub_test` for backend automated tests.
- Preserve the booking overlap exclusion constraint.
- Do not weaken CSRF, origin, or authorization checks to work around configuration problems.
- At meaningful completed milestones, suggest truthful LinkedIn and X posts; do not claim untested features are complete.
- Do not stop or reconfigure the unrelated OQMS process on port 5001 or the separate Enterprise PostgreSQL instance on port 5432.

---

## 15. Current Handoff

### What is complete

- Core TutorHub marketplace features implemented.
- Backend and frontend automated test suites implemented.
- Security hardening completed for CSRF, origin validation, and rate limiting.
- Production PostgreSQL schema deployed to Neon.
- Express API deployed to Render.
- React frontend deployed to Vercel.
- Vercel API rewrite configured.
- Render CORS/origin environment variables configured.
- Production health and database checks passed.
- Production student and tutor registration/authentication smoke tests passed.
- Production tutor discovery/profile and booking workflow manually checked.
- Initial production subject catalog populated and verified.

### Latest remote Git commit

`7c717df Configure Vercel frontend deployment`

### Current documentation task

- Review and refresh `README.md`.
- Review and refresh `PROJECT_PROGRESS.md`.
- Verify that both documents agree with the deployed architecture and current testing record.
- Commit only these two documentation files after reviewing the changes.
- Push the documentation commit to `main`.
- Verify the remote branch head and the final file contents.

**Preserve all application code and existing project state. Do not overwrite or stage unrelated files.**
