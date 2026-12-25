# AquaGrid Core - Requirements

## Functional Requirements
- CRUD operations for water zones
- Pagination, sorting, filtering
- Search zones by city
- Status tracking (ACTIVE, WARNING, CRITICAL)
- Validation for all inputs
- Prevent duplicate zones

## System Requirements
- Java 21+
- Spring Boot 4+
- PostgreSQL 14+
- Maven

## API Standards
- REST architecture
- JSON responses
- Proper HTTP status codes
- Consistent response wrapper

## Security
- JWT authentication (implemented)
- Role-based access control (planned; roles are stored but not enforced)

## Non-Functional Requirements
- Scalable architecture
- Clean layered design
- Maintainable code