# Vehicle Reservation Planner

A full-stack app for managing vehicle rentals: a reservations API and a web timeline of the fleet. I built it in December 2025 as a take-home technical assessment.

**Stack:** NestJS, TypeScript, PostgreSQL, Prisma, React, Tailwind CSS, Docker Compose, Jest

## What it does

- Creates, updates and cancels reservations, with one-way rentals between locations
- Checks which vehicles are free for a class, location and date range
- Assigns vehicles, and warns when a booking overlaps another one
- Suggests or auto-assigns vehicles using a rule-based score
- Records every reservation change in an audit log, with old and new values
- Shows reservations and vehicles on a timeline

The web app covers the timeline and auto-assignment. Everything else is available through the API and its Swagger page.

## Design decisions

**Overbooking warns, it doesn't block.** Rental companies expect cancellations and no-shows. The API assigns the vehicle and returns the number of overlapping reservations, so staff can decide.

**Two bookings overlap when each starts before the other ends:**

```text
existing.dateOut < new.dateDue AND existing.dateDue > new.dateOut
```

**Finished reservations are locked.** Completed and cancelled reservations can't be modified, which keeps the audit history reliable.

## Run it locally

You need Docker.

```bash
git clone https://github.com/issakad1/Reservation-Planner-Module.git
cd Reservation-Planner-Module
docker compose up -d
docker compose exec backend npx prisma migrate deploy
docker compose exec backend node prisma/seed.js
```

- App: http://localhost:3000
- API docs (Swagger): http://localhost:3001/api/docs

## Tests

```bash
cd backend
npm install
npx prisma generate
npm test
```

There are 16 unit tests on the reservation service. They cover creation, cancellation, vehicle assignment, overbooking warnings and availability.

## Main endpoints

All routes start with `/api/v1`.

| Method | Route | Purpose |
|---|---|---|
| POST | `/reservations` | Create a reservation |
| GET | `/reservations` | List, filter and paginate |
| GET | `/reservations/availability` | Find free vehicles |
| GET | `/reservations/schedule` | Timeline data |
| PATCH | `/reservations/:id` | Update a reservation |
| DELETE | `/reservations/:id` | Cancel a reservation |
| POST | `/reservations/:id/assign-vehicle` | Assign a vehicle |
| DELETE | `/reservations/:id/assign-vehicle` | Unassign a vehicle |

## Known limits

- **Reservation numbers can clash.** The next number comes from reading the latest one, so two requests at the same moment could pick the same number. A database sequence would fix this.
- **Changes and audit entries are saved separately.** They should share one transaction, so neither can be saved without the other.
- **There is no login.** Authentication was outside the scope of the assessment.

## Author

Issa Al Kadri, issakadri911@gmail.com
