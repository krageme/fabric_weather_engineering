# fabric_weather_engineering
Repo for managing CI/CD on Fabric data engineering project.

## Branching Strategy

### Main Branches
- **main**: Production-ready code (connected to fabric-weather-prod workspace)
- **develop**: Development branch (connected to fabric-weather-dev workspace)

### Feature Branches
- Pattern: `feature/{issue-number}-{description}`
- Examples:
  - `feature/01-dmi-api-setup`
  - `feature/02-bronze-ingestion`
  - `feature/03-silver-transformation`
- Lifetime: Short-lived (1-2 weeks per feature)
- Delete after merge to develop

### Workflow
1. Create feature branch from `develop`
2. Implement and test in feature workspace
3. Commit changes to feature branch
4. Create Pull Request to `develop`
5. Review and merge
6. Delete feature branch
7. Sync `develop` workspace with latest code
8. When ready for "release": Create PR from `develop` to `main`

## Getting Started
1. Clone repository
2. Checkout `develop` branch
3. Create feature branch for your first task
4. See DEVELOPMENT.md for detailed workflow
