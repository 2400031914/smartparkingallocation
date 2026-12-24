# 🅿️ SmartParkGrid Services
### Microservices-Based Smart Parking and Booking Platform

*Building scalable, secure and cloud-ready parking infrastructure through modern backend engineering.*

SmartParkGrid is a Java-based Maven multi-module application developed using Spring Boot and Spring Cloud. It transforms a consolidated parking API into independently deployable services while preserving existing business functionality and database compatibility.

The platform integrates parking management, authentication, reservations, billing and administration through a centralized API Gateway.

## 🎯 Project Objective

Traditional parking-management applications often depend on tightly coupled components, making maintenance, scaling and deployment challenging.

SmartParkGrid addresses this challenge by separating service discovery, request routing, parking management, booking and billing into clearly defined service boundaries while maintaining compatibility with existing clients.

## 🏗️ System Architecture

| Service | Port | Responsibility |
|---|---:|---|
| Eureka Server | 8761 | Service registration and discovery |
| API Gateway | 8081 | Centralized routing and load balancing |
| Parking Service | 8080 | Authentication, zones, slots and MySQL persistence |
| Booking Service | 8082 | Reservation management and request forwarding |
| Billing Service | 8083 | Booking quotations and fare calculation |

**Client → API Gateway → Registered Microservices → MySQL**

Booking Service communicates with Billing Service for booking quotations. Billing Service retrieves the required information from Parking Service, which remains the source of truth for business transactions and persistent data.

## 🚀 Key Features

- Maven multi-module microservices architecture.
- Centralized API Gateway and Eureka service discovery.
- JWT authentication and role-based authorization.
- Parking-zone and slot management.
- Booking conflict prevention through overlap locking.
- Secure reservation and cancellation workflows.
- INR-based tariff and billing calculations.
- MySQL-backed persistent storage.
- Docker-based deployment and standardized error responses.

## 🛠️ Technology Stack

Java | Spring Boot 4.1.0 | Spring Cloud 2025.1.2 | Netflix Eureka | MySQL 8 | Maven | Docker

## ⚙️ Build and Run

Build the complete application:

```bash id="8sg3fe"
mvn clean verify
```

Create the `parkingslot` MySQL database and configure `.env` using `.env.example`.

Set a valid `MYSQL_PASSWORD` and a `JWT_SECRET` containing at least 32 characters.

Start the services:

```bash id="f4h8du"
docker compose up --build
```

Access the API through:

`http://localhost:8081/api/...`

Existing endpoints remain available under `/api/auth`, `/api/parking`, `/api/bookings`, `/api/billing` and `/api/admin`.

## 🔐 Security and Billing

Public registration creates only `USER` accounts. Administrator initialization is externally configured, and booking cancellation verifies authenticated user ownership.

Parking tariffs and booking amounts are represented in Indian Rupees (`INR`). Legacy currency fields remain temporarily available for backward compatibility.

Validation, authentication, authorization and booking-state failures return consistent HTTP status codes with standardized JSON error responses.

## 🧪 Testing and Cloud Deployment

Run focused Parking Service tests:

```bash id="t8j2bk"
mvn -pl services/parking-service test
```

The root `render.yaml` Blueprint supports cloud deployment through Render. It defines the database, service registry, application services and public API Gateway.

Review deployment resources and costs before applying the Blueprint.

## 🌱 Future Scope

- Independent database ownership for each service.
- Real-time parking occupancy monitoring.
- Distributed tracing and centralized logging.
- Event-driven inter-service communication.
- Intelligent parking recommendations.

---

*Engineering smarter parking through scalable microservices and secure service orchestration.*
