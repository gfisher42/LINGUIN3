---
inclusion: always
---

# CI/CD Strategy

## Pipeline
- This project uses **GitHub Actions** for CI/CD.
- Pipelines should be introduced as soon as we are ready to deploy beyond the local environment (i.e., when targeting the DEV environment in AWS).

## Deployment Flow
- **DEV**: Automatically deployed on merge to the main development branch.
- **PROD**: Deployed via a controlled promotion (e.g., manual approval, release branch, or tag).

## Kiro's Role
- Once GitHub Actions pipelines are in place, **Kiro should not attempt manual deployments**.
- Instead, Kiro should help author and maintain pipeline definitions (workflow YAML files), infrastructure-as-code, and deployment scripts that the pipeline executes.
- If a deployment issue arises, Kiro should help debug by reviewing pipeline logs, configuration, and code — not by running deploy commands directly.
