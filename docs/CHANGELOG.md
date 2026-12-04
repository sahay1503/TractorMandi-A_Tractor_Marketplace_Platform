# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added

- Monorepo directory structure (`backend/`, `frontend/`, `infrastructure/`, `docs/`)
- PostgreSQL 17 Docker Compose service with health check (`infrastructure/docker-compose.yml`)
- `.env.example` template for local database credentials
- `.gitignore` covering environment files, build artifacts and IDE directories
- `README.md` with project overview, technology stack and local setup instructions
- `docs/PROJECT_TRACKER.md` — milestone tracking with statuses, acceptance criteria and backlog
- `docs/ARCHITECTURE.md` — technology stack, modular monolith design and deployment architecture
- `docs/DEVELOPMENT_GUIDELINES.md` — branching strategy, commit conventions, coding standards and Definition of Done
- `docs/CHANGELOG.md` — this file
- `.amazonq/rules/project-rules.md` — persistent Amazon Q development rules for this project

### Infrastructure

- GitHub repository initialized with `main` and `develop` permanent branches
- Branch protection rules configured on `main` and `develop`
- Local development prerequisites verified: Java 21, Maven, Node.js, npm, Angular CLI, Docker Desktop, WSL2

---

[Unreleased]: https://github.com/your-org/tractor-marketplace/compare/HEAD
