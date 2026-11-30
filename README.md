# E-Commerce Backend

A backend system for an e-commerce platform, focused on RESTful API development, authentication, database management, interconnected business logic, and payment integration.

The project explores the engineering challenges involved in building a multi-module backend system rather than implementing isolated CRUD operations.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-02042B?style=for-the-badge&logo=razorpay&logoColor=white)

## Overview

This project is an independently developed e-commerce backend
designed to handle core business operations through RESTful APIs.

The primary objective is to build a maintainable backend while
addressing practical challenges involving authentication,
data relationships, business workflows, external service
integration, and state management.

## Core Features

### Authentication and Authorization

- JWT-based authentication.
- Access and refresh token management.
- Authentication middleware.
- Protected API endpoints.
- User session management.

### Product Management

- Product creation and management.
- Product information retrieval.
- Size-based product organization.
- Product availability and inventory-related business logic.

### Business Logic

- Interconnected e-commerce operations.
- Database-driven business workflows.
- Management of relationships between application entities.
- Backend processing of customer-facing operations.
- RESTful communication between clients and the server.

### Payment Integration

- Razorpay payment gateway integration.
- Test-mode payment development.
- Integration of payment operations with backend workflows.

> Payment integration is currently under development and
> is not intended for live financial transactions.

### Redis Integration

- Redis integration for backend data management.
- Local Redis development using Docker.
- Experience configuring a remote Redis instance through Upstash.
- Integration of an in-memory data store alongside the
  primary database.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Node.js | Server-side runtime |
| Express.js | REST API development |
| JWT | Authentication and token management |
| Redis | In-memory data store |
| Docker | Local service containerization |
| Razorpay | Payment gateway integration |
| Git & GitHub | Version control |

## Backend Architecture

The project follows a modular approach to backend development,
with an emphasis on separating HTTP request handling,
authentication, business logic, and database operations.

High-level request lifecycle:

```mermaid
flowchart TD
    A[Client Application] --> B[REST API]
    B --> C[Express Router]
    C --> D[Middleware]
    D --> E[Business Logic]
    E --> F[(Primary Database)]
    E -.-> G[(Redis)]
    E -.-> H[Razorpay Test API]
    E --> I[HTTP Response]
    I --> A
```

The architecture above represents the conceptual interaction
between the major components of the backend.

## Engineering Focus

This project focuses on the following backend engineering
principles:

- Separation of concerns.
- Modular application development.
- Authentication lifecycle management.
- Database relationship management.
- Reusable middleware.
- RESTful API design.
- Integration with external services.
- Management of interconnected business operations.
- Maintainability and extensibility.

## Getting Started

### Prerequisites

Before running the project locally, ensure that the following
dependencies are available:

- Node.js
- npm
- Git
- Docker
- Access to the required database
- Redis instance
- Razorpay test credentials for payment development

### Clone the Repository

```bash
git clone https://github.com/krish1245j/Ecommerce-Backend.git
cd Ecommerce-Backend
```

### Install Dependencies

From the application directory containing `package.json`:

```bash
npm install
```

### Start Redis Locally

A local Redis instance can be created using Docker:

```bash
docker run -d \
  --name ecommerce-redis \
  -p 127.0.0.1:6379:6379 \
  redis:7-alpine
```

Alternatively, a compatible managed Redis instance can be used.

### Environment Configuration

Configure the environment variables required by the application,
including:

- Application port.
- Database connection credentials.
- JWT access token secret.
- JWT refresh token secret.
- Redis connection configuration.
- Razorpay test API credentials.

Refer to the application's configuration files for the exact
environment variable names.

Never commit environment files, API keys, database credentials,
or authentication secrets to version control.

### Running the Application

After configuring the database, Redis, and environment variables,
use the appropriate development script defined in `package.json`.

Available npm scripts can be inspected using:

```bash
npm run
```

## Technical Challenges

The development of this project involves several practical
backend engineering challenges:

- Managing dependencies between multiple business modules.
- Maintaining consistency across interconnected operations.
- Handling access and refresh token lifecycles.
- Integrating Redis with the application.
- Managing product availability and inventory-related logic.
- Connecting external payment services with internal workflows.
- Keeping business logic maintainable as the application grows.

## Project Status

**Active Development**

The project is currently being developed and refined, with
particular attention to correctness, maintainability, and
backend reliability.

The application is intended for local development and technical
demonstration. Production deployment and live payment processing
are not currently supported.

## Development Roadmap

- [ ] Complete and verify payment processing workflows.
- [ ] Improve request validation and error handling.
- [ ] Strengthen database transaction management.
- [ ] Improve Redis caching strategies.
- [ ] Implement payment idempotency and webhook verification.
- [ ] Expand automated unit and integration testing.
- [ ] Add Swagger/OpenAPI documentation.
- [ ] Introduce background job processing.
- [ ] Implement structured logging and monitoring.
- [ ] Introduce API rate limiting.
- [ ] Add CI/CD workflows.
- [ ] Prepare the application for production deployment.

## Author

**Krish Kumar**

Backend Developer | BCA Undergraduate

Interested in backend engineering, database systems,
distributed systems, and scalable application architecture.

GitHub: [krish1245j](https://github.com/krish1245j)
