---
inclusion: always
---

# Testing Standards

## General
- Unit tests are expected for all front-end and back-end code changes.
- When implementing a new feature or fixing a bug, include corresponding unit tests in the same change.
- Do not skip tests for "trivial" changes — if it ships, it should be tested.

## Front End (React)
- Use a standard React testing library (e.g., Vitest + React Testing Library).
- Test component rendering, user interactions, and key state transitions.
- Mock external dependencies (API calls, context providers) at the boundary.

## Back End (.NET)
- Use xUnit (or the project's established test framework) for all back-end tests.
- Test service/business logic independently from controllers.
- Use mocks/stubs for external dependencies (databases, HTTP clients, AWS services).

## Coverage
- Aim for meaningful coverage — prioritize critical paths and edge cases over raw percentage.
