# SmartParkGrid Services

ParkGrid is a Maven multi-module Spring Boot 4.1.0 application. The original parking API has been organized into independently deployable services while maintaining existing business logic, database compatibility, and client endpoints.

| **Module** | **Application** | **Port** | **Responsibility** |
|---|---|---|---|
| `eureka` | `eureka-server` | 8761 | Service registry |
| `gateway` | `api-gateway` | 8081 | API routing and load balancing |
| `services/parking-service` | `parking-service` | 8080 | Authentication, parking zones, slots and MySQL operations |
| `services/booking-service` | `booking-service` | 8082 | Booking management and request forwarding |
| `services/billing-service` | `billing-service` | 8083 | Billing and booking quotations |

Booking calls Billing for `/api/bookings/{id}/quote`, and Billing obtains the required information from the Parking Service. The Parking Service remains responsible for transactions, JWT authentication, role enforcement, booking conflicts, tariffs, cancellations and database persistence.

This architecture separates application responsibilities while keeping existing clients compatible.

## Local Build and Run

The root `pom.xml` manages all modules and uses Spring Boot `4.1.0` with Spring Cloud `2025.1.2`. Build the complete project using:

```bash
mvn clean verify
```

Create a database named `parkingslot` in MySQL 8. Copy `.env.example` to `.env` and configure `MYSQL_PASSWORD` and a 32+ character `JWT_SECRET`.

The application does not provide default fallback credentials and will fail to start if required secrets are missing. Start the services using:

```bash
docker compose up --build
```

Access the application through `http://localhost:8081/api/...`. Eureka registration is enabled by default and can be configured using `EUREKA_ENABLED`, `EUREKA_REGISTER` and `EUREKA_FETCH`.

## Service Communication

The API Gateway provides a common entry point for client requests and forwards them to the respective services. Eureka handles service registration and discovery.

Booking Service communicates with Billing Service for quotations, while Billing Service retrieves pricing information from Parking Service. Direct service URLs can also be used for diagnostics.

## Deploy to Render

The root `render.yaml` Blueprint defines the MySQL 8.4 database, Eureka Server, three application services and the public API Gateway.

Create a Blueprint from this GitHub repository in Render and review the generated resources before deployment. Render generates the database and JWT secrets, and the Gateway URL is assigned after successful deployment.

The Blueprint uses six Starter services and a 10 GB persistent disk, with an estimated starting cost of approximately **$44.50/month**, excluding bandwidth, taxes and additional usage. Review the final deployment cost before applying.

## API Endpoints and Currency

Existing endpoints remain available under `/api/auth`, `/api/parking`, `/api/bookings`, `/api/billing` and `/api/admin`.

Parking rates and booking amounts are represented in Indian Rupees (`INR`) using fields such as `rateInr`, `ratePerHourInr`, `amountInr`, `totalInr` and `revenueInr`. Older `*Cents` fields remain available temporarily for client compatibility.

`GET /api/bookings/mine` is restricted to authenticated users with the `USER` role. `POST /api/bookings/{id}/cancel` verifies booking ownership before cancellation. Admin tokens receive `403 Forbidden` for these user-only endpoints.

## First Administrator

Public registration creates only `USER` accounts. For initial administrator creation, configure the following variables in `.env` for one startup:

```env
ADMIN_BOOTSTRAP_ENABLED=true
ADMIN_BOOTSTRAP_EMAIL=admin@example.com
ADMIN_BOOTSTRAP_PASSWORD=use-a-strong-password
```

The administrator account is created only if the email does not already exist. Set `ADMIN_BOOTSTRAP_ENABLED=false` after the first successful startup.

## Error Responses

| Status Code | Description |
|---|---|
| 400 | Validation failures |
| 401 | Missing or invalid credentials |
| 403 | Insufficient permissions |
| 404 | Requested resource not found |
| 409 | Invalid booking state transition |

All error responses use a common JSON `error` field to maintain a consistent API response format.

## Tests

Run the focused Parking Service tests or verify the complete Maven project using:

```bash
mvn -pl services/parking-service test
mvn clean verify
```
