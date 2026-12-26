# BRCTC — Database Schema

## Database

MySQL

## Database Name

brctc_db

## Database Ownership

Primary developer: Frontend and Database Developer

Backend developer: Integration and business logic

## Planned Tables

### Account Management

- users
- roles
- permissions
- user_roles
- role_permissions
- saved_passengers
- password_reset_tokens

### Railway Network

- stations
- trains
- routes
- route_stops
- train_schedules
- train_runs
- coaches
- seats
- travel_classes
- quotas

### Reservation System

- bookings
- booking_passengers
- seat_reservations
- waitlist
- fares
- payments
- tickets
- cancellations
- refunds

### Journey Management

- train_running_status
- platform_updates
- notifications

### Smart Travel

- station_nodes
- station_edges
- seat_exchange_requests
- attractions

### Administration

- audit_logs

## Database Rules

- Use primary keys and foreign keys.
- Use snake_case for database names.
- Maintain schema changes using Flyway.
- Store migrations in database/migrations.
- Store dummy data in database/seeds.
- Never modify an applied migration.
- Coordinate schema changes with both developers.
- Use database transactions for reservations.
- Do not commit database credentials.
- Hibernate must validate the finalized schema.

## Status

Schema design pending.

Table names are preliminary and may change
during detailed database design.