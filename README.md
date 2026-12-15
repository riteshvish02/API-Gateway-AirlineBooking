# Airline Booking Microservices — API Gateway & Distributed Backend

[![Node.js](https://img.shields.io/badge/Node.js-Express-16a34a?style=flat-square&logo=nodedotjs)](https://nodejs.org/)
[![MySQL](https://img.shields.io/badge/Database-MySQL%20%2B%20Sequelize-0284c7?style=flat-square&logo=mysql)](https://sequelize.org/)
[![RabbitMQ](https://img.shields.io/badge/Messaging-RabbitMQ-ff6600?style=flat-square&logo=rabbitmq)](https://www.rabbitmq.com/)
[![Docker](https://img.shields.io/badge/Container-Docker-2563eb?style=flat-square&logo=docker)](https://www.docker.com/)

A **Dockerized, event-driven microservices backend** for airline search, transactional seat booking, and asynchronous notifications — designed to prevent concurrent double-booking using SQL transactions and row-level concurrency control.

---

## Microservices Architecture

This repository (`API-Gateway-AirlineBooking`) acts as the central entry point coordinating three downstream services:

```mermaid
flowchart LR
    C[Client] --> GW[API Gateway :3001<br/>JWT Auth • RBAC • Rate Limiter • Reverse Proxy]
    GW -->|/flightsService| FS[Flights Service<br/>Airplanes • Airports • Flights • Seats]
    GW -->|/bookingsService| BS[Booking Service<br/>REPEATABLE_READ Transactions • Row Locks]
    BS -->|HTTP Seat Check & Deduct| FS
    BS -->|Publish Notification Job| RMQ[(RabbitMQ)]
    RMQ -->|Async Consume| RS[Reminder & Email Service<br/>Ticket & Confirmation Emails]
```

### Service Repositories
| Service | Responsibility | Repository |
| :--- | :--- | :--- |
| **API Gateway** *(this repo)* | JWT authentication, RBAC (`user_roles`), IP rate limiting (`express-rate-limit`), reverse proxy routing (`http-proxy-middleware`) | [`API-Gateway-AirlineBooking`](https://github.com/riteshvish02/API-Gateway-AirlineBooking) |
| **Flights Service** | Manages airplanes, cities, airports, flight schedules, and seat inventory | [`FlightsService-AirlineBooking`](https://github.com/riteshvish02/FlightsService-AirlineBooking) |
| **Booking Service** | Transactional ticket booking, cancellation, and payment state transitions | [`BookingService-AirlineBooking`](https://github.com/riteshvish02/BookingService-AirlineBooking) |
| **Reminder Service** | Consumes RabbitMQ booking events to dispatch confirmation & reminder emails asynchronously | [`Reminder-service-AirlineBooking`](https://github.com/riteshvish02/Reminder-service-AirlineBooking) |

---

## Key Engineering Highlights

- **Double-Booking Prevention:** Booking workflows wrap inventory checks and seat deductions inside Sequelize SQL transactions (`REPEATABLE_READ` isolation + row-level locking) so concurrent booking requests for the last seat serialize cleanly instead of overselling.
- **API Gateway Security & Traffic Control (`src/index.js`):**
  - **JWT + RBAC:** Verifies signed tokens (`jsonwebtoken`), hashes passwords (`bcrypt`), and enforces role-based permissions (`user`, `role`, `user_roles` models/migrations).
  - **Rate Limiting:** Protects downstream microservices from burst abuse using `express-rate-limit`.
  - **Reverse Proxy:** Routes `/flightsService` and `/bookingsService` cleanly via `http-proxy-middleware` with auth middleware guards.
- **Off-Path Async Notifications:** Email dispatch is decoupled from booking latency by publishing events to **RabbitMQ**, consumed independently by the Reminder Service.
- **Clean Layered Architecture:** Follows `Routes -> Middlewares -> Controllers -> Services -> Repositories -> Models (Sequelize)` with centralized `Winston` logging and structured error responses.

---

## Tech Stack

- **Runtime & Framework:** Node.js, Express 4
- **Database & ORM:** MySQL (`mysql2`), Sequelize & Sequelize CLI (Migrations + Seeders)
- **Auth & Security:** `jsonwebtoken`, `bcrypt`, `express-rate-limit`, `express-session`, `cookie-parser`
- **Messaging & Proxy:** RabbitMQ, `http-proxy-middleware`
- **DevOps & Logging:** Docker, Docker Compose, Winston

---

## Local Setup

### Option 1: Docker Compose (API Gateway)
```bash
docker compose up --build
```
Starts the API Gateway on port `3001`.

### Option 2: Manual Setup
```bash
npm install

# Run Sequelize database migrations & seed roles
npx sequelize db:migrate --migrations-path src/migrations
npx sequelize db:seed:all --seeders-path src/seeders

# Start dev server
npm run dev
```

### Required Environment Variables (`.env`)
```env
PORT=3001
SALT_ROUNDS=8
JWT_SECRET=your_jwt_secret
JWT_EXPIRY=1d
SESSION_SECRET=your_session_secret
FLIGHT_SERVER=http://localhost:3000
BOOKING_SERVER=http://localhost:4000
```

---

## Author
**Ritesh Vishwakarma** — [Portfolio](https://riteshvish.vercel.app/) · [GitHub](https://github.com/riteshvish02) · [LinkedIn](https://www.linkedin.com/in/ritesh-vishwakarma-1021a4257/)
