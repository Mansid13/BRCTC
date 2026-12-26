# BRCTC — Project Specification

## Project Overview

BRCTC is an independent railway reservation and smart
travel platform using simulated railway data.

## Team

- Developer 1: Frontend and Database
- Developer 2: Backend and AI Integration
- Separate GitHub accounts
- One shared GitHub repository

## Technology Stack

### Backend
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- Maven
- JWT
- Redis
- Groq API
- WebSocket
- Flyway
- Swagger / OpenAPI
- JUnit
- Mockito

### Database
- MySQL
- Shared development database
- Separate local development databases

### Frontend
- Framework to be finalized
- Jade Whisper design system
- 32 designed screens
- Responsive layouts
- Modern animations

## Project Scope

- 10–11 railway stations
- Dummy trains
- Simulated railway routes
- Simulated train schedules
- Functional booking engine
- Simulated payments and refunds
- Actual Groq API integration

## Core Features

1. Login
2. Registration
3. Password reset
4. Homepage
5. Train search
6. Animated railway network map
7. Train search filters
8. Train details and class selection
9. Passenger details
10. Booking review and fare calculation
11. Simulated payments
12. Ticket confirmation
13. My journeys
14. PNR and running status
15. Cancellation and refunds
16. Notifications
17. User profile and saved passengers
18. Station navigation
19. Smart group booking
20. Missed train assistant
21. AI journey planner
22. Explore Bharat
23. Platform change alerts
24. Voluntary seat exchange
25. Multilingual AI assistant
26. Admin dashboard
27. Train and station management
28. Schedule management
29. Seat availability management
30. Platform update management
31. Attraction management
32. User and permission management

## Architecture

- Modular monolith
- Package-by-feature backend structure
- REST APIs
- Frontend communicates through backend APIs
- MySQL is the primary source of persistent data
- Redis supports caching and temporary seat holds
- Groq supports AI-powered features
- Database transactions prevent duplicate seat bookings

## Project Rules

- No real payments
- No real railway bookings
- No hardcoded credentials
- No secrets committed to GitHub
- No direct frontend access to the database
- AI must not invent availability or booking information
- Database schema changes must be coordinated
- API changes must be documented