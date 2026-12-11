---
name: spring-boot-backend
description: Conventions for the Spring Boot, Java 25, Gradle, PostgreSQL, Kafka modular-monolith backend. Use when designing, implementing, testing, reviewing or security-checking backend code for the order-management system.
---

# Spring Boot backend conventions

## Stack

| Concern | Choice |
|---|---|
| Language | Java 25 (Gradle toolchain), no preview features |
| Framework | Spring Boot 4.1.x, the latest stable line when this was written |
| Build | Gradle 9.x, Kotlin DSL, version catalog in `gradle/libs.versions.toml` |
| Database | PostgreSQL, Flyway migrations |
| Messaging | Apache Kafka via Spring for Apache Kafka |
| Auth | OAuth2 resource server, JWTs from an external OIDC identity provider |
| Modularity | Spring Modulith to declare and verify module boundaries |
| Tests | JUnit 5, Mockito, Testcontainers (PostgreSQL, Kafka) |

Before bumping or relying on a version, check the official Spring Boot system-requirements page for the exact Java and Gradle support. Spring Boot 4 split starters into smaller modules and moved to newer Spring Framework and Jackson major versions. Confirm starter and package names in the 4.x docs rather than from memory.

## Layout

```
src/main/java/<base>/
  <module>/                  one package per module (order, inventory, ...)
    api/                     public: facade interfaces, DTOs, events. The only package other modules may use
    internal/                everything else: controllers, services, entities, repositories
  shared/                    ids, money, error handling, security config (kept small)
src/main/resources/db/migration/   V<n>__<module>_<what>.sql
```

- Modules talk through `api` types or Kafka events. Never import another module's `internal`.
- Add a Modulith verification test (`ApplicationModules.of(...).verify()`) so a boundary break fails the build.
- Each module's tables use a prefix or schema of the module name. No cross-module foreign keys or joins.

## API

- REST, JSON, versioned in the path (`/api/v1/...`). Document with OpenAPI generated from code and checked in CI.
- Controllers are thin: validate, call one service method, map to DTO.
- Request and response DTOs are separate from JPA entities. Never return an entity.
- Validate every request with Bean Validation (`@Valid`) and check business rules in the service.
- Errors use RFC 9457 `ProblemDetail`. Use 400 validation, 401/403 auth, 404 missing, 409 state conflict or optimistic-lock failure, 422 business-rule rejection.
- Collections are paginated with a maximum page size.
- `POST` that creates an order or payment requires an `Idempotency-Key` header. Store the key with the result and return the original result on a repeat.

## Persistence

- Transaction boundary is the service method. Keep transactions short and never call a remote service inside one.
- Use optimistic locking (`@Version`) on orders and inventory rows. Retry or return 409 on conflict.
- State changes go through one method that checks the state machine, writes the audit row and writes the outbox row in the same transaction.
- Money is `BigDecimal` with an explicit currency and scale, stored as `numeric`. Never `double`.
- Time is `Instant` in UTC, stored as `timestamptz`.
- Watch for N+1 queries. Use fetch joins or projections on list endpoints.
- Migrations are forward-only and reviewed. Never edit a migration that has shipped.

## Kafka and events

- **Transactional outbox**: write the event to an `outbox` table in the same transaction as the state change. A relay publishes it. Never publish to Kafka inside the business transaction.
- Topics: `<domain>.<aggregate>.<event>.v<n>`. Key by `orderId`.
- Envelope fields are defined in the `retail-order-management` skill.
- Consumers are idempotent: record processed `eventId` values. Handle duplicates and out-of-order delivery.
- Retry with backoff, then a dead-letter topic. Alert on dead-letter volume.
- Schemas are versioned and changes are backward compatible. Test with a contract or serialization test.

## Security

- The app is a resource server. It validates the JWT signature, issuer, audience and expiry against the identity provider's JWKS. It never issues tokens or stores passwords.
- Map IdP claims to authorities in one place. Enforce access with method security (`@PreAuthorize`) at the service layer, not only on URLs.
- Object-level checks: a customer reads only their own orders. A store associate is limited to the `storeId` in their token.
- No secrets in the repo. Read them from environment or a secret manager. Configure by profile (`local`, `test`, `prod`).
- Never log tokens, card data or full personal data. Use structured logs with a correlation id.
- Enable CORS only for the known frontend origin.

## Testing

- Unit tests for domain rules and the state machine, including every illegal transition.
- Integration tests with Testcontainers for repositories, migrations, the outbox relay and Kafka consumers.
- Web-layer tests for status codes, validation and security (401, 403, wrong-owner 404 or 403).
- One test per acceptance criterion, named with the AC id.
- A concurrency test for the oversell rule and the double-submit rule.
- Tests must be deterministic. No sleeps. Use awaiting helpers with timeouts. A flaky test is a failure.

## Operations

- Spring Boot Actuator: health (liveness and readiness), metrics, with endpoints locked down.
- Metrics for orders placed, state transitions, outbox lag, consumer lag, dead-letter count.
- Graceful shutdown on. Configuration via environment.
- Build: `./gradlew build` runs tests, Modulith verification and static checks.

## Anti-patterns (reject in review)

- Entity returned from a controller.
- Business logic in a controller or repository.
- Field injection. Use constructor injection.
- Kafka send inside the database transaction without an outbox.
- A module reading another module's tables.
- Floating-point money.
- Catching `Exception` and continuing.
- `@Transactional` on a method that calls a remote service.
- Disabling security or validation to make a test pass.

## Checklist before handoff

- `./gradlew build` passes, including Modulith verification.
- New migration exists and applies on an empty database.
- Every endpoint has validation, authorization and an error-case test.
- Every state change writes an audit row and an outbox event.
- OpenAPI spec regenerated.
