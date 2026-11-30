# Tractor Marketplace Platform

A two-sided digital marketplace connecting tractor buyers, sellers, dealers and manufacturers.

## Project Overview

The platform enables users to explore and purchase new tractors with assistance from assigned sales managers, or buy and sell used tractors directly without brokers or commissions.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Angular |
| Backend | Java 21, Spring Boot |
| Architecture | Modular Monolith |
| Database | PostgreSQL 17 |
| Build Tool | Maven |
| Containerization | Docker |
| Version Control | Git and GitHub |
| CI/CD (Planned) | GitHub Actions |
| Orchestration (Planned) | Kubernetes |

## Repository Structure

- `frontend/` — Angular application
- `backend/` — Spring Boot application
- `infrastructure/` — Database and deployment configurations
- `docs/` — Architecture and technical documentation

## Branching Strategy

The project follows a simplified GitFlow development model.

- `main` — Production-ready code
- `develop` — Development integration
- `feature/*` — Feature development
- `bugfix/*` — Non-production bug fixes
- `release/*` — Release preparation and QA
- `hotfix/*` — Critical production fixes

## Local Development Setup

Prerequisites:

- Java 21
- Maven
- Node.js and npm
- Angular CLI
- Docker Desktop
- Git

Copy `.env.example` to `.env` and configure local database credentials.

Start PostgreSQL from the infrastructure directory using:

`docker compose up -d`

Verify the container status using:

`docker ps`

## Project Status

Currently under active development.

## Development Practices

- Feature-based development
- Conventional commit messages
- Pull request-based integration
- Automated testing
- Environment-specific deployment configurations
- Secure credential management