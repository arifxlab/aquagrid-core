# AquaGrid Core

**Spring Boot REST API for managing water distribution zones, secured with JWT.**

AquaGrid Core stores water zones and works out each zone's status from its water level, so clients cannot set a status that contradicts the reading.

**Stack:** Java 21 · Spring Boot 4 · Spring Security · Spring Data JPA · PostgreSQL · JJWT · springdoc OpenAPI · Maven

## Features

- Registration and login with BCrypt-hashed passwords and one-hour JWTs
- Stateless security: everything except auth and the API docs needs a token
- Create, read, update and delete zones, with pagination, sorting, city search and status filter
- Bean Validation, unique zone names, and one consistent response format for data and errors
- Automatic created and updated timestamps through JPA auditing

| Water level | Status |
|---|---|
| 0–40 | `CRITICAL` |
| above 40, up to 70 | `WARNING` |
| above 70, up to 100 | `ACTIVE` |

## Architecture

```mermaid
flowchart TD
    C["Client"] --> F["JwtAuthenticationFilter"] --> Ctl["Controllers<br/>DTO validation"]
    Ctl --> S["Services<br/>status rules"] --> R["JPA repositories"] --> DB[("PostgreSQL")]
    Ctl -.-> M["WaterZoneMapper<br/>entity and DTO"]
    S -.->|"exceptions"| H["GlobalExceptionHandler"]
```

## API

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/auth/register`, `/api/auth/login` | Create an account; get a token |
| `POST` `GET` | `/api/zones` | Create; list with `page`, `size` and `sortBy` |
| `GET` `PUT` `DELETE` | `/api/zones/{id}` | Read, update, delete |
| `GET` | `/api/zones/search?city=` | Find by city |
| `GET` | `/api/zones/status/{status}` | Filter by status |

```bash
curl -X POST http://localhost:8080/api/zones \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"zoneName": "Karachi Central", "city": "Karachi", "waterLevel": 65}'
```

```json
{
  "success": true,
  "message": "Zone created successfully",
  "data": {"id": 1, "zoneName": "Karachi Central", "city": "Karachi", "waterLevel": 65.0, "status": "WARNING"},
  "errorCode": null
}
```

The response also includes timestamps. Errors use the same shape: a duplicate name returns `409` with `ZONE_ALREADY_EXISTS`, and invalid input returns `400` with `VALIDATION_ERROR`.

## Run it locally

You need JDK 21 and PostgreSQL. Docker is an easy way to get the database:

```bash
git clone https://github.com/arifxlab/aquagrid-core.git
cd aquagrid-core

docker run -d --name aquagrid-postgres -p 5432:5432 \
  -e POSTGRES_DB=aquagrid -e POSTGRES_PASSWORD=change-me postgres:17

export SPRING_DATASOURCE_PASSWORD=change-me     # PowerShell: $env:SPRING_DATASOURCE_PASSWORD="change-me"
sh mvnw spring-boot:run                         # Windows: .\mvnw.cmd spring-boot:run
```

Swagger UI is at <http://localhost:8080/swagger-ui.html>. Use `SPRING_DATASOURCE_URL` and `SPRING_DATASOURCE_USERNAME` to point at a different database. Hibernate creates the tables on startup.

## Tests

```bash
sh mvnw test      # needs the database running
```

There is currently one test, which checks that the application context starts.

Last verified December 2026 with JDK 21 in a Linux container: the build passed, and registration, login, zone creation, listing, duplicate handling, validation errors and rejection of missing or invalid tokens were checked against the running service.

## Limitations

- **The JWT signing key is a constant in `JwtService`.** It must move to external configuration before any deployment.
- Users have a role, but no endpoint checks it yet. Any signed-in user can manage zones.
- The schema comes from `ddl-auto=update`; there are no versioned migrations.
- There are no unit or API tests yet.
