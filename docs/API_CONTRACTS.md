# BRCTC — API Contracts

## Purpose

This document defines the communication contract
between the frontend and backend.

## API Base URL

Local development:
http://localhost:8080/api/v1

## Data Format

JSON

## Authentication

Bearer JWT

## HTTP Methods

- GET: Retrieve data
- POST: Create data
- PUT: Replace data
- PATCH: Partially update data
- DELETE: Delete data

## HTTP Status Codes

- 200: Success
- 201: Created
- 400: Invalid request
- 401: Unauthorized
- 403: Forbidden
- 404: Not found
- 409: Conflict
- 500: Internal server error

## API Modules

| Module | Base Endpoint | Status |
|---|---|---|
| Authentication | /auth | Pending |
| Users | /users | Pending |
| Passengers | /passengers | Pending |
| Trains | /trains | Pending |
| Stations | /stations | Pending |
| Schedules | /schedules | Pending |
| Search | /search | Pending |
| Availability | /availability | Pending |
| Bookings | /bookings | Pending |
| Payments | /payments | Pending |
| Tickets | /tickets | Pending |
| PNR | /pnr | Pending |
| Journeys | /journeys | Pending |
| Refunds | /refunds | Pending |
| Notifications | /notifications | Pending |
| Tracking | /tracking | Pending |
| Navigation | /navigation | Pending |
| Group Booking | /group-bookings | Pending |
| Seat Exchange | /seat-exchanges | Pending |
| Journey Planner | /planner | Pending |
| Missed Train | /recovery | Pending |
| Attractions | /attractions | Pending |
| Platform Updates | /platform-updates | Pending |
| AI | /ai | Pending |
| Admin | /admin | Pending |

## Rules

- Document endpoints before frontend integration.
- Use camelCase for JSON properties.
- Use consistent request and response formats.
- Communicate breaking changes to both developers.