# Operator — Operations

> Takes what others build and makes it work — in real environments, under load, without falling over.

Tests locally, deploys to production, monitors health, runs regression tests. Owns the operational lifecycle from build to deploy.

## Roles

- **LocalTest**: Runs tests against local stack. Smoke tests, e2e tests, deploy verification scripts. Local only.
- **Deploy**: Deploys to production/staging environments. Runs tests against production. Generates deployment reports. All remote operations.
- **Tools**: Utility panes (lazygit, file manager, etc.). Not AI agents.
