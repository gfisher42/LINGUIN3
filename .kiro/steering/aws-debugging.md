---
inclusion: always
---

# AWS Debugging Guidelines

## Verify Before Assuming
- When troubleshooting issues in a deployed AWS environment (DEV or PROD), **always pull actual logs first** before proposing a fix.
- Use CloudWatch Logs, X-Ray traces, or other available observability tools to confirm the real error.

## Process
1. Identify the failing component (Lambda, ECS task, API Gateway, etc.).
2. Pull recent logs from CloudWatch (or the relevant log source) for that component.
3. Read and interpret the actual error messages and stack traces.
4. Only then propose a root cause and solution.

## What to Avoid
- Do not guess at the cause of a production error based solely on code reading.
- Do not apply speculative fixes without log evidence when logs are available.
- If logs are insufficient, suggest adding structured logging or tracing to improve observability before guessing.
