# Project Tracker — Tractor Marketplace Platform

## Project Overview

A two-sided digital marketplace connecting tractor buyers, sellers, dealers and manufacturers.

- New tractors: Buyers explore inventory from manufacturers and receive assistance from assigned sales managers.
- Used tractors: Sellers list tractors directly; buyers contact sellers without brokers or commissions.
- Primary roles: Buyer, Seller, Dealer, Sales Manager, Admin.

---

## Status Reference

| Status | Meaning |
|---|---|
| BACKLOG | Defined but not yet scheduled |
| READY | Scoped, dependencies met, ready to start |
| IN PROGRESS | Actively being developed |
| CODE REVIEW | Implementation complete, awaiting review |
| TESTING | In QA or integration testing |
| DONE | Validated, merged and confirmed complete |
| BLOCKED | Cannot proceed — blocker documented |

---

## Milestones

### TM-001 — Repository and Infrastructure Foundation

| Field | Detail |
|---|---|
| Status | DONE |
| Branch | `chore/TM-001-project-documentation` |
| Merged into | `develop` → `main` |

**Acceptance Criteria (all met):**

- [x] Java 21 installed and verified
- [x] Maven installed and verified
- [x] Node.js and npm installed
- [x] Angular CLI installed and verified
- [x] PowerShell execution policy issue resolved
- [x] Docker Desktop and WSL2 configured
- [x] PostgreSQL 17 running via Docker Compose
- [x] PostgreSQL container health check passing
- [x] Database `tractor_marketplace` created and verified
- [x] Monorepo directory structure created (`frontend/`, `backend/`, `infrastructure/`, `docs/`)
- [x] GitHub repository initialized
- [x] Initial commits pushed
- [x] Permanent `main` and `develop` branches created
- [x] GitHub branch protection configured

**Dependencies:** None

**Development History:**

| Commit | Message |
|---|---|
| `2f11765` | chore: initialize monorepo project structure |
| `54dfc37` | chore(infra): configure PostgreSQL with Docker Compose |
| `4aea2da` | docs: add project overview and development guidelines |

**Known Blockers:** None

---

### TM-002 — Spring Boot Project Initialization

| Field | Detail |
|---|---|
| Status | READY |
| Branch | `feature/TM-002-spring-boot-init` (to be created) |

**Scope:**

- Initialize Spring Boot 3.x project under `backend/` using Spring Initializr or Maven archetype.
- Configure `application.yml` for DEV profile.
- Verify application starts and connects to the PostgreSQL container.

**Acceptance Criteria:**

- [ ] Spring Boot application starts without errors
- [ ] `application.yml` uses environment variables for database credentials
- [ ] No credentials hardcoded in any source file
- [ ] Application connects to the PostgreSQL 17 container
- [ ] Maven build passes (`mvn clean verify`)

**Dependencies:** TM-001

**Known Blockers:** None

---

### TM-003 — PostgreSQL Integration and Flyway Migrations

| Field | Detail |
|---|---|
| Status | BACKLOG |
| Branch | `feature/TM-003-flyway-migrations` (to be created) |

**Scope:**

- Add Spring Data JPA and Flyway dependencies.
- Configure Flyway migration baseline.
- Create initial schema migration script.

**Acceptance Criteria:**

- [ ] Flyway runs on application startup
- [ ] Baseline migration script present under `db/migration/`
- [ ] Schema version tracked in `flyway_schema_history`
- [ ] No raw SQL schema changes outside of Flyway scripts

**Dependencies:** TM-002

---

### TM-004 — Angular Project Initialization

| Field | Detail |
|---|---|
| Status | BACKLOG |
| Branch | `feature/TM-004-angular-init` (to be created) |

**Scope:**

- Initialize Angular 22 project under `frontend/`.
- Configure environment files for DEV and PROD.
- Verify `ng serve` runs successfully.

**Acceptance Criteria:**

- [ ] Angular project scaffolded under `frontend/`
- [ ] Default app compiles without errors (`ng build`)
- [ ] Environment configuration files present for DEV and PROD
- [ ] No API keys or secrets in source files

**Dependencies:** TM-001

---

### TM-005 — Modular Monolith Architecture Setup

| Field | Detail |
|---|---|
| Status | BACKLOG |
| Branch | `feature/TM-005-modular-monolith` (to be created) |

**Scope:**

- Define backend module boundaries (e.g., `user`, `listing`, `inquiry`, `notification`).
- Establish package structure enforcing module isolation.
- Document inter-module communication contracts.

**Acceptance Criteria:**

- [ ] Module package structure defined and documented
- [ ] No cross-module direct entity access
- [ ] Inter-module communication via service interfaces or application events
- [ ] Architecture decision recorded in `docs/ARCHITECTURE.md`

**Dependencies:** TM-002

---

### TM-006 — Global Exception Handling

| Field | Detail |
|---|---|
| Status | BACKLOG |
| Branch | `feature/TM-006-exception-handling` (to be created) |

**Scope:**

- Implement `@RestControllerAdvice` for centralized error handling.
- Define standard error response DTO.
- Handle validation errors, not-found errors and unexpected exceptions.

**Acceptance Criteria:**

- [ ] All unhandled exceptions return a structured JSON error response
- [ ] HTTP status codes are semantically correct
- [ ] No stack traces exposed in API responses
- [ ] Unit tests cover primary error scenarios

**Dependencies:** TM-002

---

### TM-007 — Swagger / OpenAPI Documentation

| Field | Detail |
|---|---|
| Status | BACKLOG |
| Branch | `feature/TM-007-openapi` (to be created) |

**Scope:**

- Add `springdoc-openapi` dependency.
- Configure Swagger UI accessible in DEV only.
- Annotate initial controllers.

**Acceptance Criteria:**

- [ ] Swagger UI accessible at `/swagger-ui.html` in DEV profile
- [ ] Swagger UI disabled or secured in PROD profile
- [ ] OpenAPI spec generated at `/v3/api-docs`

**Dependencies:** TM-002

---

### TM-008 — Actuator Health and Monitoring

| Field | Detail |
|---|---|
| Status | BACKLOG |
| Branch | `feature/TM-008-actuator` (to be created) |

**Scope:**

- Add Spring Boot Actuator.
- Expose `health` and `info` endpoints.
- Restrict sensitive endpoints in PROD profile.

**Acceptance Criteria:**

- [ ] `/actuator/health` returns `UP` when database is reachable
- [ ] Sensitive endpoints restricted in PROD
- [ ] Liveness and readiness probes documented for Kubernetes

**Dependencies:** TM-002

---

### TM-009 — Frontend and Backend Integration

| Field | Detail |
|---|---|
| Status | BACKLOG |
| Branch | `feature/TM-009-frontend-backend-integration` (to be created) |

**Scope:**

- Configure Angular HTTP client to call backend API.
- Configure CORS on the Spring Boot side for DEV.
- Verify end-to-end connectivity with a health check call.

**Acceptance Criteria:**

- [ ] Angular app calls `/actuator/health` and displays status
- [ ] CORS configured for DEV; restrictive policy for PROD
- [ ] No hardcoded backend URLs in Angular source (use environment files)

**Dependencies:** TM-004, TM-008

---

### TM-010 — GitHub Actions CI Pipeline

| Field | Detail |
|---|---|
| Status | BACKLOG |
| Branch | `feature/TM-010-ci-pipeline` (to be created) |

**Scope:**

- Create GitHub Actions workflow for backend (`mvn clean verify`).
- Create GitHub Actions workflow for frontend (`ng build`, `ng test`).
- Trigger on pull requests targeting `develop`.

**Acceptance Criteria:**

- [ ] CI runs automatically on pull requests to `develop`
- [ ] Backend build and test step passes
- [ ] Frontend build and test step passes
- [ ] No secrets stored in workflow files

**Dependencies:** TM-002, TM-004

---

## Known Blockers

None at this time.
