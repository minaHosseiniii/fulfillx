# FulfillX

**FulfillX** is a microservices-based order fulfillment platform built with Java 17, Spring Boot, and Spring Cloud.

The project demonstrates the design and implementation of a distributed backend system, focusing on microservices architecture, inter-service communication, distributed transaction management, security, fault tolerance, caching, observability, and automated testing.

## Architecture Overview

FulfillX consists of seven independent business microservices supported by centralized infrastructure components.

### Business Services

| Service | Responsibility |
|---|---|
| **Customer Service** | Customer profile and information management |
| **Catalog Service** | Product catalog and product information management |
| **Order Service** | Order creation and order lifecycle management |
| **Inventory Service** | Inventory and stock availability management |
| **Payment Service** | Payment processing and transaction management |
| **Delivery Service** | Shipment and delivery management |
| **Notification Service** | Notifications triggered by business events |

Each business service maintains its own database, following the **Database per Service** pattern.

### Infrastructure Services

| Component | Responsibility |
|---|---|
| **API Gateway** | Centralized API entry point and request routing |
| **Config Server** | Centralized application configuration |
| **Eureka Server** | Service registration and discovery |
| **Apache Kafka** | Asynchronous inter-service communication |
| **Redis** | Application caching |
| **Keycloak** | Identity and access management |
| **Prometheus** | Application metrics collection |
| **Grafana** | Metrics visualization and monitoring |

## Inter-Service Communication

FulfillX uses both synchronous and asynchronous communication patterns, depending on the requirements of each interaction.

### Synchronous Communication

**Spring Cloud OpenFeign** is used for synchronous communication between services.

This allows a service to invoke another service's API and receive an immediate response when required.

### Asynchronous Communication

**Apache Kafka** is used for event-driven communication between services.

Services publish and consume events without requiring direct synchronous interaction between producers and consumers.

This approach reduces temporal coupling and supports loosely coupled business workflows.

## Distributed System Patterns

FulfillX applies distributed system patterns to address challenges related to data consistency, reliability, and communication across independent services.

### Saga Pattern — Choreography-Based

FulfillX implements the **Choreography-based Saga pattern** to coordinate distributed business workflows across multiple services.

Instead of relying on a central orchestrator, participating services coordinate the workflow through domain events exchanged via Apache Kafka.

Each service executes its own local transaction and publishes events that trigger subsequent actions in other services.

### Transactional Outbox Pattern

The **Transactional Outbox pattern** addresses the dual-write problem that occurs when a service needs to update its database and publish an event.

Business data changes and outgoing events are persisted within the same local database transaction. The events can then be published to Kafka through the Outbox mechanism.

### Idempotency

Idempotency mechanisms help prevent duplicate processing when messages or requests are delivered more than once.

This is particularly important in distributed workflows where retries and repeated event delivery can occur.

## Resilience and Fault Tolerance

FulfillX uses **Resilience4j** to improve service resilience and handle downstream service failures.

Implemented resilience capabilities include:

- Circuit Breaker
- Configurable sliding window
- Failure rate thresholds
- Open and half-open states
- Automatic recovery after service failures

Circuit breakers are integrated with service communication to help prevent cascading failures when a downstream service becomes unavailable.

## Security

The platform uses **Keycloak** and Spring Security to handle authentication and authorization.

Security components include:

- OAuth 2.0 Resource Server
- JWT-based authentication
- Token issuer validation
- Audience validation
- Role-based authorization

The API Gateway provides a centralized entry point, while service-level security protects application endpoints.

## Caching

**Redis** is used as a distributed caching solution.

Spring Cache abstractions are integrated with Redis to reduce repeated database access and improve response efficiency for frequently accessed data.

## Observability and Monitoring

FulfillX uses **Prometheus** and **Grafana** for application monitoring.

Spring Boot Actuator and Micrometer expose application metrics, which are collected by Prometheus and visualized through Grafana dashboards.

The current monitoring setup focuses on:

- HTTP request metrics
- HTTP response status code distribution

The monitoring infrastructure is currently configured to scrape metrics from the Order Service.

Additional application and infrastructure metrics can be incorporated as the monitoring setup evolves.

## Continuous Integration (CI)

FulfillX uses **GitHub Actions** to automate the build and test process.

The CI workflow is triggered by pushes and pull requests targeting the `main` and `master` branches.

A matrix-based workflow independently builds and verifies all ten Maven modules:

- Customer Service
- Order Service
- Catalog Service
- Inventory Service
- Payment Service
- Delivery Service
- Notification Service
- API Gateway
- Config Server
- Discovery Server

The workflow uses **Java 17 (Temurin)** and Maven Wrapper to build and test each module.

The CI pipeline includes:

- Independent module builds
- Automated test execution
- Maven verification
- Maven dependency caching

Integration tests requiring external infrastructure and tests tagged for external dependencies are excluded from the CI workflow. These tests remain part of the project and can be executed separately in a suitable local environment.

The current pipeline focuses on continuous integration. Automated container image publishing and deployment are not part of the current implementation.

## Technology Stack

### Backend
- Java 17
- Spring Boot 4.1.1
- Spring Cloud 2025.1.3
- Spring Data JPA
- Hibernate
- PostgreSQL
- Flyway
- MapStruct
- Bean Validation
- OpenAPI / Swagger

### Distributed Systems
- Spring Cloud Gateway
- Spring Cloud Config
- Netflix Eureka
- Spring Cloud OpenFeign
- Apache Kafka 4.1
- Redis 7.4
- Resilience4j

### Security
- Spring Security
- OAuth 2.0 Resource Server
- Keycloak 26.8.2
- JWT

### Monitoring
- Spring Boot Actuator
- Micrometer
- Prometheus
- Grafana

### Testing and Infrastructure
- JUnit 5
- MockMvc
- Docker
- Docker Compose
- Maven
- GitHub Actions

## Running Locally

### Prerequisites

- Java 17
- Docker
- Docker Compose

### 1. Clone the Repository

```bash
git clone <repository-url>
cd FulfillX
```

### 2. Configure Environment Variables

Create a local environment file:

```bash
cp .env.example .env
```

Configure the required environment variables in `.env`.

### 3. Start Infrastructure

Start the infrastructure components using Docker Compose:

```bash
docker compose up -d
```

This starts the databases, Kafka, Redis, Keycloak, Prometheus, and Grafana.

### 4. Run Application Services

Application services are currently executed locally from the IDE.

Start the Config Server and Eureka Server first, followed by the API Gateway and business services, ensuring that their dependencies are available.

### 5. API Documentation

Swagger UI:

```text
http://localhost:8080/swagger-ui/index.html
```

### 6. Run Tests

Navigate to the required service module and execute:

```bash
./mvnw clean verify
```

This runs the module's Maven verification lifecycle, including its configured tests.

## Monitoring Endpoints

| Component | URL |
|---|---|
| API Gateway | http://localhost:8080 |
| Config Server | http://localhost:8888 |
| Eureka Dashboard | http://localhost:8761 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Keycloak | http://localhost:8180 |

## Postman Collection

The Postman collection is available at:

```text
postman/FulfillX.postman_collection.json
```

Import the collection into Postman to test the available APIs.

## Project Structure

The repository contains independent business service modules, infrastructure components, monitoring configuration, and API testing resources.

```text
FulfillX/
├── customer-service/
├── order-service/
├── catalog-service/
├── inventory-service/
├── payment-service/
├── delivery-service/
├── notification-service/
├── api-gateway/
├── config-server/
├── discovery-server/
├── config-repo/
├── monitoring/
│   └── prometheus/
├── postman/
├── .github/
│   └── workflows/
│       └── ci.yml
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Project Objectives

FulfillX is a practical backend engineering project designed to demonstrate:

- Microservices architecture and service decomposition
- Database per Service
- Synchronous and asynchronous inter-service communication
- Event-driven architecture with Kafka
- Choreography-based Saga
- Transactional Outbox pattern
- Idempotent message processing
- Authentication and authorization
- Fault tolerance and resilience
- Distributed caching
- Application observability and monitoring
- Containerized infrastructure
- Automated testing
- Continuous Integration with GitHub Actions
