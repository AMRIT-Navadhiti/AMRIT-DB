# CLAUDE.md - AMRIT-DB

## Project Overview

AMRIT-DB is a Spring Boot application that manages database schema creation and versioned migrations for the AMRIT platform using Flyway. It provisions and maintains the schema for all four AMRIT databases, enabling consistent local and environment setup.

## Tech Stack

- Java 17
- Spring Boot 3.3.2
- Flyway (database migration)
- MySQL 8.0
- Spring Data JPA
- Lombok
- Maven (build tool)
- WAR packaging

## Build and Run

```bash
# Build
mvn clean install -DENV_VAR=local

# Run migrations
mvn spring-boot:run -DENV_VAR=local

# Package
mvn -B package --file pom.xml
```

### Configuration

- Copy `src/main/environment/common_example.properties` to `common_local.properties` and edit.
- Environment selected via `-DENV_VAR=<env>` (local, test, ci).

## Database Schemas

Flyway migrations are organized under `src/main/resources/db/migration/` for four databases:

| Directory | Database | Purpose |
|-----------|----------|---------|
| `dbiemr/` | `db_iemr` | Main AMRIT database (users, services, masters, transactions) |
| `dbreporting/` | `db_reporting` | Reporting and analytics |
| `dbidentity/` | `db_identity` | Beneficiary identity (primary) |
| `db1097identity/` | `db_1097_identity` | Beneficiary identity (1097 helpline profile) |

## Package Structure

Base package: `com.db.piramalswasthya`

| Class/Package | Description |
|---------------|-------------|
| `AmritDbApplication` | Spring Boot entry point |
| `config/FlywayConfig` | Flyway configuration for multi-database migrations |
| `config/FlywayMigrator` | Executes migrations across all databases |
| `config/DatasourceConfig` | Datasource configuration |
| `config/JdbcTemplateConfig` | JDBC template setup |
| `controller/VersionController` | Version/health endpoint |
| `service/VersionService` | Version service |
| `data/FlywaySchemaVersion` | Schema version entity |

## Architecture Notes

- Multi-database Flyway setup: configures separate Flyway instances for each of the 4 databases
- Migrations are SQL-based (not Java-based)
- Each database has independently versioned migrations (V1, V2, etc.)
- The `init.sql` in `amrit-local-setup/` (in AMRIT-DevOps) creates the empty databases before migrations run
- Dockerfile with `entrypoint.sh` for containerized deployment

## CI/CD

- GitHub Actions: `pacakage.yml` (note: filename has typo), `build-on-pull-request.yml`, `sast.yml`
