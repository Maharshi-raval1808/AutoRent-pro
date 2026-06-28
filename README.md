# Vehicle Rental System

This project is a vehicle rental platform built as a set of FastAPI microservices. It is organized into separate services for the core rental domain and for authentication/authorization.

## Overview

The application is split into two independent services:

- Backend service: handles the main rental business logic such as users, vendors, vehicles, bookings, payments, reviews, and admin operations.
- Auth service: handles authentication, authorization, user identity, and token-related flows.

This separation makes the system easier to scale, maintain, and evolve independently.

## Architecture

The system follows a microservice architecture:

- The backend service exposes the main API for the platform.
- The auth service exposes authentication-specific endpoints.
- Both services communicate over HTTP.
- The backend service can validate auth through the auth service.
- Each service has its own application structure, dependencies, and database migrations.

### High-level flow

1. Client requests hit the backend service.
2. Backend service handles business operations and may call the auth service for authentication or validation.
3. Each service uses its own database and migration workflow.
4. Docker Compose runs both services together for local development.

## Project Structure

```text
vehicle_rental_system-main/
├── auth/                  # Authentication microservice
│   ├── app/               # FastAPI app and modules
│   ├── alembic/           # Database migrations
│   ├── requirements.txt
│   └── Dockerfile
├── backend/               # Main business logic microservice
│   ├── app/               # FastAPI app and modules
│   ├── alembic/           # Database migrations
│   ├── requirements.txt
│   └── Dockerfile
├── compose.yaml           # Docker Compose configuration
└── README.md              # Project documentation
```

## Technologies

- Python 3
- FastAPI
- Uvicorn
- SQLAlchemy
- Alembic
- PostgreSQL
- Docker
- Docker Compose

## Services

### Backend Service

- Main API entry point: backend/app/main.py
- Port: 8000
- Container name: fastapi_app

### Auth Service

- Authentication API entry point: auth/app/main.py
- Port: 8001
- Container name: auth_app

## Docker Setup

The project uses Docker Compose to run both services together.

### Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose
- PostgreSQL running locally or accessible via the configured connection string

### Run with Docker Compose

From the project root, run:

```bash
docker compose up --build
```

This will build and start:

- backend on http://localhost:8000
- auth on http://localhost:8001

### Stop containers

```bash
docker compose down
```

## Environment Configuration

Both services use environment variables for database access. The Compose file currently points to PostgreSQL databases using connection strings such as:

- Backend database: `vehicle_rental_system_backend`
- Auth database: `auth_db`

If your local PostgreSQL setup differs, update the database URLs in [compose.yaml](compose.yaml) accordingly.

## Database Migrations

Each service includes Alembic migrations.

### Backend migrations

```bash
cd backend
alembic upgrade head
```

### Auth migrations

```bash
cd auth
alembic upgrade head
```

## Development Notes

- The backend and auth services are designed to work independently.
- The architecture is suitable for future expansion with additional services such as notifications, payments, or reporting.
- Docker makes it easy to run the full stack in a consistent environment.

## Suggested Next Improvements

- Add a dedicated database service to Docker Compose.
- Add Redis for caching and background task support.
- Add Nginx/API gateway for centralized routing.
- Add API documentation and authentication flow examples.
- Add CI/CD pipelines for automated testing and deployment.
