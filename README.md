# SmartHub — E-commerce Application

A full-stack e-commerce application developed between July
and August 2025 as an independent software engineering
learning project based on the Roadmap.sh backend learning path.

**Original assignment:**
[E-Commerce API](https://roadmap.sh/projects/ecommerce-api)

The project explores full-stack development, relational
databases, containerization, authentication, and
service-oriented architecture.

## Features

- User registration and authentication
- JWT-based authentication and role-based authorization
- User profiles
- Product catalog and product detail pages
- Administrative product management
- Shopping cart management
- Product quantity management
- Request validation and centralized error handling
- Responsive user interface
- Experimental payment service integration

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS, Lucide |
| Backend | Node.js, Express, TypeScript |
| Main database | PostgreSQL, Prisma ORM |
| Payment service | Java 21, Spring Boot, Gradle |
| Payment database | PostgreSQL, Spring Data JPA |
| Authentication | JWT, bcrypt |
| Validation | Zod |
| Infrastructure | Docker, Docker Compose |
| Design | Excalidraw |

## Architecture

```text
Frontend (Next.js)
        |
        v
Backend API (Express)
        |
        +-- PostgreSQL (main database)
        |
        +-- Payment service (Spring Boot)
                    |
                    +-- PostgreSQL (payment database)
```

The payment service was introduced as a separate component
to explore communication between backend services.

Payment processing remains incomplete.

## Project Structure

```text
backend/
  prisma/             Database schema and seed script
  src/
    errors/           Centralized error handling
    middleware/       Authentication and authorization
    routers/          REST API endpoints
    utils/            Backend utilities
    validators/       Request validation

frontend/
  public/             Static assets and branding
  src/
    app/              Next.js App Router pages
    components/       Reusable UI components
    design/           Original design wireframes
    hooks/            React hooks
    lib/              API clients
    styles/           Global styles

services/
  payment-service/    Java Spring Boot payment service

docker-compose.yml    Local development infrastructure
```

## API Overview

| Base path | Responsibility |
| --- | --- |
| `/api/auth` | Authentication |
| `/api/product` | Product management |
| `/api/me` | User-related operations |
| `/api/cart` | Shopping cart management |
| `/api/services/payment` | Experimental payment integration |

## Environment Configuration

The backend requires a `backend/.env` file:

```dotenv
DATABASE_URL=postgresql://user:password@postgres:5432/main-db
JWT_TOKEN=replace_with_a_secure_secret
INITIAL_ADMIN_EMAIL=admin@example.com
INITIAL_ADMIN_PASSWORD=replace_with_a_secure_password
```

The payment service requires its own environment configuration
in `services/payment-service/.env`:

```dotenv
SPRING_DATASOURCE_URL=jdbc:postgresql://postgres-payment:5432/payment-db
SPRING_DATASOURCE_USERNAME=pay-user
SPRING_DATASOURCE_PASSWORD=replace_with_a_secure_password
```

These are illustrative development values. Database credentials
must match the corresponding Docker Compose configuration.

## Local Development

Docker Compose configurations are preserved for historical
reference.

The root configuration defines the frontend, backend, and
two PostgreSQL databases. The payment service was developed
separately and is not enabled in the root configuration.

The original development setup may require adjustments
before it can be executed in a modern environment.

## Project Status

This project is preserved as a historical learning project.

The original implementation, design assets, configuration,
and Git history are retained.

The payment service is incomplete. Dependencies and
infrastructure are no longer actively maintained.

This application is not intended for production use.

## Author

Patrik Bajzik

- [GitHub](https://github.com/patrik-bajzik)
- [Website](https://www.patrikbajzik.sk/)
