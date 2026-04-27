---
inclusion: always
---

# Environment Strategy

## Environments
This project targets three environments:

1. **Local** — Developer machines, used for day-to-day development and testing.
2. **DEV** — Deployed to AWS. Used for integration testing and early validation.
3. **PROD** — Deployed to AWS. The live production environment.

## Configuration
- Environment-specific configuration should be externalized (environment variables, config files, AWS Parameter Store / Secrets Manager) — never hard-coded.
- Each environment may have its own set of resources (databases, queues, buckets, etc.). Name or tag resources with the environment to avoid collisions.

## Local Development
- The local environment should be self-contained and runnable without AWS credentials when possible (use local emulators, mocks, or Docker containers for dependencies).
- Seed data and local configuration should be documented and easy to set up.
