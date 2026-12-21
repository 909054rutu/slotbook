# SlotBook – Clinic Appointment Booking System

SlotBook is a MERN-stack clinic appointment booking application. Patients can register, find providers, view available appointment slots, and book, cancel, or reschedule appointments. Providers can manage their working hours, view their schedules, update appointment statuses, and see basic appointment statistics.

> **Project identity:** This is an appointment booking application. It is not a Todo or task-list application. Its backend uses an `Appointment` MongoDB model and appointment-specific API routes.

## Problem statement

Patients often need a simple way to find an available clinic appointment without calling the clinic. Providers also need a way to manage availability and review their daily schedule. SlotBook brings these workflows into one web application.

## Features

### Patient
- Register and log in using an email address and password.
- View the provider list.
- Select a provider and date to view available time slots.
- Book an available appointment.
- View personal appointments.
- Cancel an upcoming booked appointment.
- Reschedule an appointment to another available slot.

### Provider
- Register and log in with the provider role.
- Configure working days, start hour, end hour, and appointment slot length.
- View appointments for a selected date.
- Mark a booked appointment as completed or no-show.
- Cancel an appointment.
- View appointment totals and status statistics.

### Backend and reliability
- JWT-based authentication.
- Role-based access control for patient and provider operations.
- Password hashing with bcryptjs.
- Request validation and consistent JSON error responses.
- MongoDB persistence through Mongoose.
- A MongoDB unique partial index prevents two active bookings for the same provider and start time.
- Cancelled appointments no longer occupy the unique active-booking index, allowing the slot to be booked again.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React 18 |
| Frontend tooling | Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Token (JWT), bcryptjs |
| API testing | Jest, Supertest |
| Test database | mongodb-memory-server |

## Project architecture

```text
slotbook/
├── client/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── api.js
│       ├── App.jsx
│       ├── format.js
│       ├── main.jsx
│       ├── styles.css
│       └── components/
│           ├── AuthForm.jsx
│           ├── PatientView.jsx
│           └── ProviderView.jsx
├── server/
│   ├── package.json
│   ├── .env.example
│   ├── src/
│   │   ├── app.js
│   │   ├── index.js
│   │   ├── config/
│   │   │   └── db.js
│   │   ├── controllers/
│   │   │   ├── appointmentController.js
│   │   │   ├── authController.js
│   │   │   └── providerController.js
│   │   ├── middleware/
│   │   │   ├── asyncHandler.js
│   │   │   ├── auth.js
│   │   │   └── errorHandler.js
│   │   ├── models/
│   │   │   ├── Appointment.js
│   │   │   └── User.js
│   │   ├── routes/
│   │   │   └── index.js
│   │   └── utils/
│   │       └── slots.js
│   └── tests/
│       ├── api.test.js
│       └── slots.test.js
└── README.md
```

## How appointment booking works

1. A patient signs in and selects a provider and date.
2. The frontend requests the provider's slots from `GET /api/providers/:id/slots?date=YYYY-MM-DD`.
3. The backend generates slots from the provider's saved availability and marks already-booked slots unavailable.
4. The patient selects a slot. The frontend sends `POST /api/appointments` with the provider ID and start time.
5. The backend validates the provider, date, and slot before creating an `Appointment` document in MongoDB.
6. A unique partial index on `{ provider, start }` for documents whose status is `booked` prevents concurrent duplicate active bookings. A duplicate-key conflict is returned as HTTP `409`.

The appointment schema is defined in `server/src/models/Appointment.js`. It stores:
- `provider`: reference to the provider's User document.
- `patient`: reference to the patient's User document.
- `start`: appointment start date and time.
- `reason`: optional appointment reason.
- `status`: `booked`, `cancelled`, `completed`, or `no-show`.

## API endpoints

All endpoints below are prefixed with `/api`. Protected endpoints require a bearer token in the `Authorization` header.

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Register a patient or provider |
| POST | `/auth/login` | Public | Log in |
| GET | `/auth/me` | Authenticated | Get current user profile |
| GET | `/providers` | Authenticated | List providers |
| GET | `/providers/:id/slots?date=YYYY-MM-DD` | Authenticated | Get provider slots for a date |
| PUT | `/providers/me/availability` | Provider | Update working availability |
| POST | `/appointments` | Patient | Book an appointment |
| GET | `/appointments/mine` | Authenticated | List the current user's appointments |
| GET | `/appointments/mine?date=YYYY-MM-DD` | Authenticated | List appointments for a date |
| PATCH | `/appointments/:id/cancel` | Appointment owner | Cancel a booked appointment |
| PATCH | `/appointments/:id/reschedule` | Patient | Reschedule an appointment |
| PATCH | `/appointments/:id/status` | Provider | Mark appointment completed or no-show |
| GET | `/appointments/stats` | Provider | Get appointment statistics |

### Example booking request

```http
POST /api/appointments
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "providerId": "PROVIDER_USER_ID",
  "start": "2030-01-07T09:00:00.000Z",
  "reason": "General consultation"
}
```

The date/time above is an example only. A booking must use a future slot generated from the selected provider's configured availability.

## Prerequisites

- Node.js 18 or later.
- npm.
- MongoDB running locally, or a MongoDB Atlas connection string.

## Installation

Open a terminal in the project root.

### 1. Configure the backend

```bash
cd server
npm install
```

Create `server/.env` using `server/.env.example` as a template:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/slotbook
JWT_SECRET=replace-with-a-long-random-secret
```

For MongoDB Atlas, replace `MONGO_URI` with your own connection string. Do not commit `.env` or publish credentials.

### 2. Install frontend dependencies

Open another terminal from the project root:

```bash
cd client
npm install
```

## Run the application

Start MongoDB first.

### Backend

From the `server` directory:

```bash
npm run dev
```

The backend is configured to use port `5000` by default.

### Frontend

From the `client` directory, in a separate terminal:

```bash
npm run dev
```

Vite normally serves the frontend at:

```text
http://localhost:5173
```

The Vite development proxy forwards `/api` requests to `http://localhost:5000`.

## Manual workflow check

1. Open the frontend URL.
2. Register a user with the **provider** role and sign in.
3. Configure working days, hours, and slot duration in the provider view.
4. Open a private/incognito browser window.
5. Register a separate **patient** account and sign in.
6. Select the provider and a date with configured working hours.
7. Book an available slot.
8. Check the appointment in the patient view and provider schedule.
9. Try booking the same slot from another patient account; the second active booking should be rejected.
10. Try cancellation and rescheduling.
11. As the provider, mark an appointment completed or no-show.

## Automated tests and build

### Backend tests

From the `server` directory:

```bash
npm test
```

The test suite includes slot-generation unit tests and API integration tests. The API tests use `mongodb-memory-server`, which may download a MongoDB binary on the first run and therefore needs sufficient disk space and network access.

Coverage represented in the test files includes:
- Registration and login.
- Weak passwords, duplicate email addresses, and invalid credentials.
- Authentication and authorization.
- Provider availability validation.
- Slot listing and availability.
- Booking validation.
- Duplicate booking rejection.
- Ten concurrent booking requests for one slot, expecting one success and nine conflicts.
- Cancellation, rescheduling, appointment status, and statistics.

**Test status:** Not claimed here. Run the command above and record the actual result before submission.

### Frontend production build

From the `client` directory:

```bash
npm run build
```

**Build status:** Not claimed here. Run the command above and record the actual result before submission.

## Screenshots and demonstration

Add genuine screenshots of your running application to a folder such as `docs/screenshots/`, then embed them here. Suggested screenshots:
- Login / registration screen.
- Patient provider and slot selection.
- Patient appointment list.
- Provider availability settings.
- Provider daily schedule and statistics.

Example Markdown:

```md
![Patient booking screen](docs/screenshots/patient-booking.png)
```

A short screen recording showing a patient booking an appointment and a provider managing the schedule can also be linked here.

## Known limitations

- Times are handled in UTC; per-clinic timezone configuration is not implemented.
- Email/SMS reminders, payments, and password reset are not included.
- JWT is stored in browser local storage; an httpOnly-cookie approach would provide stronger protection against token theft through XSS.
- Authentication endpoints do not currently have rate limiting.
- Frontend automated tests are not included in the current test scripts.
- Provider availability supports one working-hours block per day; breaks, holidays, and per-date overrides are not implemented.

## AI development experience – Code0

Complete this section using your actual Code0 sessions. Do not state that Code0 performed an activity unless you used it for that activity. For each item, describe the prompt/task, the output or change, how you independently checked it, and the real outcome.

| # | Development activity | What Code0 assisted with | What I independently verified | Actual outcome |
|---|---|---|---|---|
| 1 | Understanding project architecture | Fill in from your Code0 session | Fill in after inspecting the frontend, backend, routes, and models | Fill in |
| 2 | Reviewing appointment APIs | Fill in from your Code0 session | Fill in after checking API requests and responses | Fill in |
| 3 | Reviewing MongoDB integration | Fill in from your Code0 session | Fill in after checking the connection, schemas, and stored appointment documents | Fill in |
| 4 | Debugging appointment booking | Fill in from your Code0 session | Fill in after reproducing the issue and testing the fix | Fill in |
| 5 | Reviewing tests | Fill in from your Code0 session | Fill in after running the tests and checking their output | Fill in |

## Submission checklist

Before submitting the public GitHub repository:
- [ ] Confirm the app starts locally.
- [ ] Confirm MongoDB connection works.
- [ ] Test patient and provider workflows.
- [ ] Run backend tests and record the real output.
- [ ] Run the frontend production build and record the real output.
- [ ] Add screenshots or a demo link.
- [ ] Complete the Code0 table honestly.
- [ ] Ensure `.env`, credentials, tokens, and `node_modules` are excluded from Git.
- [ ] Review the repository for secrets before making it public.
