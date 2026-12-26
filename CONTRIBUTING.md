# BRCTC — Contribution Guidelines

## Team Responsibilities

Developer 1: Frontend and Database
Developer 2: Backend and AI

## Git Workflow

1. Switch to develop.
2. Pull the latest changes.
3. Create a feature branch.
4. Implement the assigned feature.
5. Test the implementation.
6. Commit the changes.
7. Push the feature branch.
8. Create a pull request into develop.
9. Request review from the other developer.
10. Merge after approval.

## Branch Naming

feature/backend-auth
feature/frontend-homepage
feature/database-schema
fix/booking-validation

## Commit Naming

feat: add train search
fix: resolve duplicate booking
docs: update API contracts
refactor: improve booking service
test: add reservation tests
chore: configure project dependencies

## Rules

- Do not push unfinished features to main.
- Do not commit passwords or API keys.
- Do not modify another developer's module
  without coordination.
- Document API and database changes.
- Test code before merging.