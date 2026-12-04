# Architecture — Tractor Marketplace Platform

## Technology Stack

| Component | Technology | Status |
|---|---|---|
| Frontend | Angular 22 | Planned |
| Backend | Java 21, Spring Boot 3.x | Planned |
| Architecture | Modular Monolith | Planned |
| Database | PostgreSQL 17 | Implemented |
| Build Tool | Maven | Implemented |
| Database Migrations | Flyway | Planned |
| Containerization | Docker | Implemented |
| Version Control | Git and GitHub | Implemented |
| CI/CD | GitHub Actions | Planned |
| Orchestration | Kubernetes | Planned |

---

## Monorepo Structure

```
tractor-marketplace/
├── backend/          # Spring Boot application
├── frontend/         # Angular application
├── infrastructure/   # Docker Compose and deployment configs
└── docs/             # Architecture and technical documentation
```

---

## Modular Monolith Design (Planned)

The backend is structured as a modular monolith: a single deployable Spring Boot application with clearly bounded internal modules. Modules communicate through well-defined service interfaces or Spring application events — never through direct cross-module entity access.

### Proposed Module Boundaries

| Module | Responsibility |
|---|---|
| `user` | Registration, authentication, role management |
| `listing` | Tractor listings (new and used), search, filtering |
| `inquiry` | Buyer-seller and buyer-sales-manager communication |
| `notification` | Email and in-app notifications |
| `admin` | Platform administration and moderation |

### Package Convention

```
com.tractormarketplace.
├── user/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── domain/        # JPA entities (internal to module)
│   └── dto/           # Public API contracts
├── listing/
│   └── ...
└── shared/            # Cross-cutting utilities (no business logic)
```

Each module owns its domain entities. No other module may import them directly.

---

## System Boundaries

```
┌─────────────────────────────────────────────────────┐
│                    Browser Client                   │
│                  Angular 22 SPA                     │
└──────────────────────┬──────────────────────────────┘
                       │ HTTPS / REST (JSON)
┌──────────────────────▼──────────────────────────────┐
│              Spring Boot Application                │
│  ┌──────────┐ ┌─────────┐ ┌──────────┐ ┌────────┐  │
│  │   user   │ │ listing │ │ inquiry  │ │ admin  │  │
│  └──────────┘ └─────────┘ └──────────┘ └────────┘  │
│                    shared utilities                 │
└──────────────────────┬──────────────────────────────┘
                       │ JDBC / JPA
┌──────────────────────▼──────────────────────────────┐
│               PostgreSQL 17                         │
│           (Docker container — DEV)                  │
└─────────────────────────────────────────────────────┘
```

---

## Frontend–Backend Communication

- Protocol: HTTPS REST with JSON payloads.
- API versioning: URI-based (`/api/v1/...`).
- All request and response contracts use DTOs — JPA entities are never exposed directly.
- Angular environment files (`environment.ts`, `environment.prod.ts`) hold the API base URL; no URLs are hardcoded in components or services.
- CORS: permissive in DEV, restrictive in QA and PROD.

---

## Database Architecture

- Engine: PostgreSQL 17.
- Schema management: Flyway (planned). All schema changes are versioned migration scripts; no ad-hoc DDL.
- Naming: `snake_case` for tables and columns.
- Connection credentials are supplied via environment variables; never hardcoded.

### DEV Setup (Implemented)

PostgreSQL 17 runs as a Docker container defined in `infrastructure/docker-compose.yml`. Credentials are loaded from the `.env` file (excluded from version control; `.env.example` is committed as a template).

---

## Deployment Architecture (Planned)

| Environment | Infrastructure |
|---|---|
| DEV | Docker Compose on developer workstation |
| QA | Docker Compose or Kubernetes (TBD) |
| PROD | Kubernetes |

### CI/CD Flow (Planned)

```
Pull Request → GitHub Actions CI
  ├── Backend: mvn clean verify
  └── Frontend: ng build + ng test

Merge to develop → DEV deployment
Merge to main    → PROD deployment (after QA sign-off)
```

---

## Implemented vs. Planned Summary

| Component | Implemented | Planned |
|---|---|---|
| Monorepo directory structure | ✅ | |
| PostgreSQL 17 via Docker Compose | ✅ | |
| Spring Boot application | | ✅ TM-002 |
| Flyway migrations | | ✅ TM-003 |
| Angular application | | ✅ TM-004 |
| Modular package structure | | ✅ TM-005 |
| Global exception handling | | ✅ TM-006 |
| OpenAPI / Swagger UI | | ✅ TM-007 |
| Actuator health endpoints | | ✅ TM-008 |
| Frontend–backend integration | | ✅ TM-009 |
| GitHub Actions CI pipeline | | ✅ TM-010 |
