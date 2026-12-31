# Restaurant Feedback API

A Quarkus REST API for collecting and managing restaurant feedback, backed by PostgreSQL and documented with Swagger UI.

## Features

- Create, retrieve, update and delete feedback records (CRUD)
- PostgreSQL persistence with Hibernate ORM / Panache
- Interactive API documentation via Swagger UI
- Dev mode with live reload
- Native executable packaging support (GraalVM / Mandrel)

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Java 21 |
| Framework | Quarkus (REST, Hibernate ORM with Panache) |
| Database | PostgreSQL |
| API docs | SmallRye OpenAPI / Swagger UI |
| Build | Maven (wrapper included) |

## Getting started

### Prerequisites

- Java 21+
- Docker (for PostgreSQL)

### 1. Start PostgreSQL

```bash
docker run --name postgres \
  -e POSTGRES_USER=quarkus \
  -e POSTGRES_PASSWORD=quarkus \
  -e POSTGRES_DB=feedback \
  -p 5432:5432 -d postgres
```

### 2. Configure the datasource

In `src/main/resources/application.properties`:

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=quarkus
quarkus.datasource.password=quarkus
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/feedback
quarkus.hibernate-orm.database.generation=update
```

### 3. Run in dev mode

```bash
./mvnw quarkus:dev
```

- API: http://localhost:8080
- Swagger UI: http://localhost:8080/q/swagger-ui/
- Dev UI (dev mode only): http://localhost:8080/q/dev/

## Packaging

```bash
./mvnw package
java -jar target/quarkus-app/quarkus-run.jar
```

Native executable (requires GraalVM, or use a container build):

```bash
./mvnw package -Dnative
# or, without a local GraalVM install:
./mvnw package -Dnative -Dquarkus.native.container-build=true
```

## Project structure

```text
src/
├── main/
│   ├── java/          # REST resources, entities and services
│   ├── resources/     # application.properties
│   └── docker/        # Dockerfiles (JVM and native)
└── test/              # Tests
```

## Author

**Rushikesh Jadhav** — Java Backend Developer (Spring Boot, Kafka, AWS), Pune, India.
GitHub: [@Rushi-Jadhav-30](https://github.com/Rushi-Jadhav-30)
