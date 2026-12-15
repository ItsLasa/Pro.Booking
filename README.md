# Royal Mansion Resort Villa

A direct booking website and property management system (PMS) for a private luxury villa in Pussallawa, Nuwara Eliya, Sri Lanka. Guests can browse packages, check availability, book a stay, pay online, and manage their booking. Resort staff get a full Owner Console to run bookings, rooms, rates, payments, housekeeping, maintenance, guests, staff, and reports.

## Features

### Guest Website

- Public pages for the villa, packages, facilities, gallery, contact, and policies.
- Multi-step booking flow: package, availability, guest details, add-ons, review, and payment.
- Live price quotes with seasonal rates, date overrides, coupons, extra guests, add-ons, service charge, and tax.
- Reservation holds with automatic expiry to keep inventory safe.
- Online payment with PayHere (Sri Lanka) and optional bank transfer.
- Booking lookup and cancellation requests from the manage-booking page.
- iCal calendar feed for external calendar sync (booking references and blocked dates only).

### Owner Console (`/admin`)

Role-based admin login with a signed, HTTP-only session cookie and a session table.

- **Dashboard** – revenue, occupancy, arrivals, departures, pending items, and charts.
- **Bookings** – list, filter, detail, create, edit, cancel, check-in, check-out.
- **Calendar** – reservation calendar with availability blocks.
- **Guests** – guest profiles and booking history.
- **Rooms and units** – villa inventory and amenities.
- **Rates and packages** – seasonal rates, date overrides, packages, and add-ons.
- **Payments** – payment history, verification, bank slip review, and refunds.
- **Housekeeping** – task board with status flow (Dirty, Assigned, Cleaning, Ready, Inspected).
- **Maintenance** – issue tracking with priorities and assignment.
- **Reports** – revenue, occupancy, payments, and package performance.
- **Staff** – admin users with roles: Owner, Manager, Reception, Housekeeping, Maintenance, Accountant, Staff.
- **Settings** – property defaults, taxes, policies, and payment settings.
- **Audit logs** – record of admin actions and changes.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Framer Motion, GSAP, Recharts |
| Backend | Node.js, Express 5, TypeScript, Zod, Pino |
| Database | MySQL with Prisma ORM |
| Auth | bcrypt password hashes, signed HTTP-only cookie, SHA-256 session tokens, RBAC |
| Payments | PayHere (Sri Lanka), bank transfer, cash |
| Email | Resend API, with Nodemailer SMTP fallback |
| Tests | Vitest (unit and integration with Supertest) |

## Project Structure

```
.
├── apps/api/               # Express API + Prisma schema + tests
│   ├── prisma/             # schema.prisma, migrations, seed.ts
│   ├── src/
│   │   ├── config/         # Environment loading and validation
│   │   ├── lib/            # Prisma client, session, money, dates, helpers
│   │   ├── middleware/     # Auth, validation, error handling
│   │   ├── payment-providers/  # PayHere integration
│   │   ├── routes/         # Public, admin, payment, calendar, cron routes
│   │   └── services/       # Business logic (pricing, availability, bookings, etc.)
│   └── tests/              # Unit and integration tests
├── src/                    # Next.js frontend
│   ├── app/                # Public pages, /book flow, /admin console
│   ├── components/         # Shared and admin UI components
│   ├── lib/                # Frontend API client and helpers
│   └── types/              # TypeScript types
├── scripts/                # Build and cPanel packaging scripts
├── app.js                  # cPanel / Passenger entry point
└── public/                 # Static assets and uploads
```

## Local Setup

Requirements: Node.js 18+ and a MySQL database.

```bash
npm install
cp .env.example .env
# Edit .env: set DB_HOST/DB_PORT/DB_USER/DB_PASSWORD/DB_NAME (or DATABASE_URL) and secrets
npm run db:generate
npm run db:migrate
npm run db:seed
npm run dev
```

- Frontend: `http://localhost:3000` (the root path redirects to `/book`)
- API: `http://localhost:4000` (health check at `/health`)
- Next.js rewrites `/api/v1/*` to the local API during development.

The seed creates a development owner account and sample packages, rates, add-ons, and a coupon. Change the seed admin credentials before real use:

```env
ADMIN_SEED_EMAIL=owner@example.test
ADMIN_SEED_PASSWORD=ChangeMe123!
```

Admin console URL: `http://localhost:3000/admin`

## Environment Variables

Key variables (see `.env.example` for the full list):

| Variable | Purpose |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL connection parts. `DATABASE_URL` is built automatically, or set it directly. |
| `FRONTEND_URL`, `API_URL` | Public URLs used for CORS and links. |
| `NEXT_PUBLIC_API_BASE_URL` | API base URL used by the frontend (e.g. `https://api.example.com/api/v1`). |
| `PORT` | API server port (default `4000`). |
| `SESSION_SECRET` | Signs admin session cookies. |
| `CRON_SECRET` | Protects cron endpoints (sent as `x-cron-secret` header). |
| `MANAGE_BOOKING_TOKEN_SECRET` | Signs guest booking management tokens. |
| `ICAL_FEED_SECRET` | Signs iCal feed tokens. |
| `PAYHERE_*` | PayHere mode (sandbox/live), merchant ID and secret, notify/return/cancel URLs. |
| `RESEND_API_KEY`, `EMAIL_FROM` | Resend email delivery. |
| `SMTP_*` | Nodemailer SMTP fallback. |
| `ADMIN_NOTIFICATION_EMAIL` | Receives internal booking notifications. |
| `BOOKING_HOLD_MINUTES` | Expiry time for unpaid booking holds (default `15`). |

In production, missing or development-default secrets are replaced with random 64-character values at startup.

## Available Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Runs the Next.js frontend and API together. |
| `npm run dev:web` / `npm run dev:api` | Runs one side only. |
| `npm run build` | Builds Prisma client, API, and frontend (low-memory mode). |
| `npm run build:web` / `npm run build:api` | Builds one side only. |
| `npm run start` | Starts the production server through `app.js`. |
| `npm run start:web` / `npm run start:api` | Starts one side only. |
| `npm run typecheck` | Type checks frontend and API. |
| `npm run lint` | Runs Next.js lint. |
| `npm run test` | Runs all Vitest tests. |
| `npm run test:unit` / `npm run test:integration` | Runs one test group. |
| `npm run db:generate` / `db:migrate` / `db:seed` | Prisma client, migrations, and seed data. |
| `npm run package:cpanel` | Creates a cPanel deployment archive. |

## API Overview

All routes are under `/api/v1`. Responses use a shared envelope: `{ success, data }` or `{ success: false, error: { code, message } }`.

### Public

- `GET /public/packages`, `GET /public/packages/:slug`
- `GET /public/add-ons`
- `POST /availability/search`, `GET /availability/occupied`
- `POST /quotes`
- `POST /bookings/hold`
- `GET /bookings/:reference/status`
- `POST /bookings/:reference/cancellation-request`
- `POST /payments/payhere/create`, `POST /payments/payhere/notify`
- `POST /payments/bank-transfer`
- `GET /calendar/:token.ics`

### Admin (requires `rmv_admin_session` cookie)

- Auth: `POST /admin/auth/login`, `GET /admin/auth/me`, `POST /admin/auth/logout`
- Bookings, calendar, rooms, rates, packages, add-ons, payments
- Guests, housekeeping, maintenance, reports, staff, settings, audit logs

### Cron

- `POST /cron/expire-holds` with header `x-cron-secret`

## Booking Safety

- Availability uses the standard overlap rule: `existingCheckIn < requestedCheckOut` and `existingCheckOut > requestedCheckIn`.
- Holds recalculate price and availability inside a serializable Prisma transaction.
- Cancelled and expired bookings do not occupy inventory.
- Rate limits protect holds, login attempts, and booking status lookups.

## Testing

```bash
npm run test
```

Unit tests cover money, dates, references, and email helpers. Integration tests cover admin authentication with Supertest.

## Deployment

See the detailed guides for each target:

- `DEPLOYMENT.md` – frontend, API, MySQL, and reverse proxy notes.
- `CPANEL_DEPLOYMENT_GUIDE.md` – cPanel with Passenger and `app.js`.
- `PAYHERE_SETUP.md` – PayHere sandbox and live configuration.
- `ADMIN_GUIDE.md` – admin login and operational workflows.
- `BOOKING_ENGINE.md` – architecture, commands, and endpoint details.

## Security Notes

- No real secrets are included in this repository.
- Use HTTPS in production so admin session cookies are sent as secure.
- Use least-privilege MySQL credentials.
- Back up the database daily and keep booking, payment, and audit tables for the required retention period.
