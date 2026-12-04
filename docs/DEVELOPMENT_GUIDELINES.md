# Development Guidelines — Tractor Marketplace Platform

## Git Branching Strategy

The project follows a simplified GitFlow model.

| Branch | Purpose |
|---|---|
| `main` | Production-ready code only |
| `develop` | Integration branch for completed features |
| `feature/*` | New feature development |
| `bugfix/*` | Non-production bug fixes |
| `chore/*` | Tooling, configuration, documentation |
| `release/*` | Release preparation and QA stabilization |
| `hotfix/*` | Critical production fixes |

Branch naming: `<type>/TM-<id>-short-description`
Example: `feature/TM-002-spring-boot-init`

---

## Conventional Commit Messages

Format: `<type>(<scope>): <short description>`

| Type | When to use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `chore` | Tooling, config, dependencies |
| `docs` | Documentation only |
| `refactor` | Code change with no behavior change |
| `test` | Adding or updating tests |
| `ci` | CI/CD pipeline changes |
| `perf` | Performance improvement |

Examples:
```
feat(listing): add tractor search endpoint
fix(user): correct password validation logic
chore(infra): update Docker Compose healthcheck
docs: update ARCHITECTURE.md with module boundaries
test(listing): add unit tests for ListingService
```

Breaking changes: append `!` after the type and add a `BREAKING CHANGE:` footer.

---

## Pull Request Workflow

1. Create a branch from `develop` following the naming convention.
2. Implement the task; keep commits atomic and descriptive.
3. Open a pull request targeting `develop`.
4. Ensure CI checks pass before requesting review.
5. At least one approval required before merge.
6. Squash or rebase merge — no merge commits on `develop`.
7. Delete the source branch after merge.
8. Update `docs/PROJECT_TRACKER.md` task status after merge is confirmed.

---

## Coding Standards

### Backend (Java / Spring Boot)

- Java 21; use records for immutable DTOs where appropriate.
- Constructor injection only — no `@Autowired` on fields.
- DTOs for all API request and response contracts; never expose JPA entities through public APIs.
- Service layer holds business logic; controllers are thin.
- Repository interfaces extend Spring Data JPA; no native queries unless justified.
- Validation via Jakarta Bean Validation annotations on DTOs.
- All public service methods documented with Javadoc when behavior is non-obvious.

### Frontend (Angular / TypeScript)

- Strict TypeScript mode enabled.
- Standalone components preferred over NgModules (Angular 22).
- Services injected via constructor; no direct HTTP calls in components.
- Environment files for all environment-specific values.
- Reactive forms for complex forms; template-driven for simple cases.
- Observables unsubscribed via `takeUntilDestroyed` or `async` pipe.

---

## Secure Credential Management

- Never hardcode credentials, API keys or secrets in source files.
- Use `.env` for local development; `.env` is excluded from version control via `.gitignore`.
- `.env.example` is committed as a template with placeholder values only.
- CI/CD secrets stored in GitHub Actions encrypted secrets — never in workflow YAML files.
- Production secrets managed via a secrets manager (to be decided at PROD setup).

---

## Testing Requirements

| Layer | Requirement |
|---|---|
| Backend unit tests | JUnit 5 + Mockito; cover service layer logic |
| Backend integration tests | Spring Boot Test + Testcontainers for database tests |
| Frontend unit tests | Jest or Karma/Jasmine; cover services and components |
| API contract tests | Verified via Swagger/OpenAPI spec (TM-007) |

Minimum coverage targets are defined per milestone. Tests must pass before a PR is approved.

---

## Definition of Done

A task is DONE when all of the following are true:

- [ ] All acceptance criteria in `PROJECT_TRACKER.md` are met
- [ ] Code reviewed and approved by at least one team member
- [ ] All automated tests pass in CI
- [ ] No secrets or credentials in committed code
- [ ] `docs/PROJECT_TRACKER.md` updated to DONE
- [ ] `docs/CHANGELOG.md` updated if user-facing behavior changed
- [ ] Branch merged into `develop` and source branch deleted

---

## Deployment Strategy

| Environment | Trigger | Infrastructure |
|---|---|---|
| DEV | Local `docker compose up` | Developer workstation |
| QA | Merge to `develop` (planned CI/CD) | TBD |
| PROD | Merge to `main` after QA sign-off | Kubernetes (planned) |

Environment-specific configuration is supplied via environment variables; no environment-specific logic in application source code beyond Spring profiles (`dev`, `qa`, `prod`).
