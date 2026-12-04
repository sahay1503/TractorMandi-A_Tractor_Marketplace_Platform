# Amazon Q — Project Rules: Tractor Marketplace Platform

## Technology Stack

Always use the finalized stack. Do not introduce alternatives unless explicitly approved.

- Frontend: Angular 22, TypeScript (strict mode)
- Backend: Java 21, Spring Boot 3.x, Maven
- Database: PostgreSQL 17, Flyway for all schema changes
- Architecture: Modular Monolith
- Containerization: Docker

## Architecture

- Follow the modular monolith structure defined in `docs/ARCHITECTURE.md`.
- Each module owns its domain entities. No cross-module entity imports.
- Inter-module communication via service interfaces or Spring application events only.

## Backend Rules

- Use constructor injection. Never use `@Autowired` on fields.
- Use DTOs for all API request and response contracts.
- Never expose JPA entities directly through public APIs.
- All schema changes must be Flyway versioned migration scripts. No ad-hoc DDL.
- Validate request DTOs using Jakarta Bean Validation annotations.
- Service layer holds business logic. Controllers are thin.

## Frontend Rules

- Follow Angular and TypeScript best practices.
- Use environment files for all environment-specific values. No hardcoded URLs.
- Services handle HTTP calls. Components do not call HTTP directly.

## Security

- Never hardcode credentials, API keys or secrets in any source file.
- Never commit `.env` or any file containing real credentials.
- CI/CD secrets belong in GitHub Actions encrypted secrets only.

## Code Quality

- Prefer maintainable, production-quality code over unnecessary complexity.
- Do not introduce dependencies that are not required by the current task.
- Explain significant architectural decisions in comments or `docs/ARCHITECTURE.md`.

## Testing

- Write appropriate unit tests for service layer logic.
- Write integration tests for database interactions using Testcontainers.
- Write unit tests for Angular services and components.
- Tests must pass before a task is considered complete.

## Task Discipline

- Implement only the currently assigned task. Do not expand scope.
- Do not modify files unrelated to the current task.
- Do not automatically commit, push or merge code without explicit approval.
- Do not mark a task DONE until validation and merge are confirmed by the project owner.

## After Each Task

Report the following before closing the task:

1. Files created or modified
2. Test results
3. Assumptions made
4. Known issues or limitations

Then update `docs/PROJECT_TRACKER.md` with the new task status.
