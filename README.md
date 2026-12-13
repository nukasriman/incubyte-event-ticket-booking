# Afterglow — Event Ticket Booking

A full stack event ticket booking application built for the Incubyte TDD Kata. The app includes a React and Tailwind CSS single page interface, an Express REST API, and a persistent SQLite database (SQLite compiled to WebAssembly).

## Features

- Register and sign in with hashed passwords and expiring bearer tokens.
- Browse upcoming events and search by event name, venue, and category; filter by category.
- Book one or more seats. Availability is decremented in a database transaction, and each booking keeps the price paid as a snapshot.
- View personal bookings and cancel a booking before its event starts. Cancellation is limited to the booking owner, cannot be repeated, and restores the seats atomically.
- Admins can create, edit, delete events, and add seats. Admins are provisioned through environment variables; public registration always creates a regular user.
- Event codes are unique; invalid ticket quantities, insufficient inventory, duplicate codes, and past events are rejected with useful errors.
- Responsive event discovery UI, event booking dialog, account forms, bookings page, and admin event creation.

## Requirements

- Node.js 20 or later and npm.
- No external database server or native compiler is needed. SQLite stores data in `server/data/tickets.db` by default.

## Run locally

1. Copy `.env.example` to `server/.env`, then change `JWT_SECRET`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` to private values. Keep the `.env` file out of Git.
2. Install dependencies from this directory:

   ```sh
   npm install
   npm --prefix server install
   npm --prefix client install
   ```

3. Start the backend and frontend in two terminals:

   ```sh
   npm --prefix server run dev
   npm --prefix client run dev
   ```

4. Open <http://localhost:5173>. The API listens on <http://localhost:3001>.

The first server start creates the administrator from `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` if that email is not already in the database. For a hosted deployment, set the same variables in the hosting provider's secret settings. To move the database, set `DATABASE_FILE` to a writable path.

## Tests and build

From this directory:

```sh
npm --prefix server test
npm --prefix client run build
```

The API tests use Node's built-in test runner, an isolated in-memory SQLite database, and Supertest. They cover registration validation, duplicate accounts and event codes, protected access, search, booking totals and inventory, insufficient seats, cancellation ownership and idempotency, and booking past events. See [`TEST_REPORT.md`](TEST_REPORT.md) for the recorded run.

## API outline

All routes are prefixed with `/api`.

| Method | Route | Access | Purpose |
| --- | --- | --- | --- |
| POST | `/auth/register` | Public | Create a regular user account |
| POST | `/auth/login` | Public | Authenticate and receive a token |
| GET | `/events` | Public | List upcoming events; supports `q`, `category`, `from`, `to`, and `maxPrice` |
| GET | `/events/:id` | Public | View event details |
| POST | `/events` | Admin | Create an event |
| PUT | `/events/:id` | Admin | Update an event |
| DELETE | `/events/:id` | Admin | Delete an event without booking history |
| POST | `/events/:id/add-seats` | Admin | Add seats to an event |
| POST | `/events/:id/book` | Signed in | Book tickets with `{ "tickets": 2 }` |
| GET | `/bookings/me` | Signed in | List the current user's bookings |
| POST | `/bookings/:id/cancel` | Booking owner | Cancel before event start |

Send protected requests with `Authorization: Bearer <token>`. API errors use `{ "error": "..." }`.

## Design notes

- The booking and cancellation flows use SQLite transactions. A conditional seat update prevents overselling in the single API process.
- Prices are stored on the booking record so later event price updates do not change the cost of existing bookings.
- Date and time values are stored in UTC ISO format. The UI displays them in the viewer's local timezone.
- Registration never accepts a role field. The admin account comes from environment configuration instead of a public endpoint.
- Events with booking history are not hard-deleted because that would erase booking references.
- In a production deployment, configure a strong unique `JWT_SECRET`, HTTPS, secure rate limits, CSRF protections if using cookies, and a managed database/backups.

## My AI Usage

I used ChatGPT (OpenAI) to help translate the assessment into an implementation plan and draft the initial backend, database schema, frontend, API tests, and documentation. I reviewed the generated code and adjusted the application structure and UI, then ran the tests and production build recorded in `TEST_REPORT.md`. AI generated a substantial part of the first implementation, so I am responsible for understanding each route, transaction, and test before submitting and for explaining the design in an interview. The current chat coding environment does not expose an exact raw chat-export file; the assessment requires the original, unedited exported history for every AI session. Export and place that history in `prompts/` before publishing the repository. Do not submit a summary in place of the export.

## Screenshots

### Event discovery

![Event discovery screen](event-discovery.jpg)

This screenshot shows three clearly labeled sample events stored in the local demo database. They are sample listings for demonstrating event discovery, not real event announcements.

More screenshots can be added after populating the app with test events and opening the booking, My Bookings, and administrator screens. Do not include real credentials or personal data.

## Before submitting

- The supplied Git bundle has one snapshot commit, not a visible Red–Green–Refactor workflow. The assessment explicitly asks for a test-first commit history; do not claim the existing code was developed test-first. Continue by creating genuine test-first commits as you review and extend the solution.
- Add the required original AI chat export to `prompts/` and add screenshots of the application running.
- Publish a Git repository or create the requested Git bundle, then submit its link through the assessment form.
- Add the assessment's AI co-author trailer to every commit that contains AI-assisted work. Use the tool name and trailer format requested in the assessment; explain your AI usage in the interview.

## License

Assessment submission; all rights reserved by the author.
