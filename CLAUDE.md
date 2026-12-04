# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Discodeit — a Discord-like chat backend (Codeit sprint mission 06). Spring Boot 4.1.2, Java 17, Spring Data JPA/Hibernate, PostgreSQL, MapStruct, Lombok, springdoc-openapi (Swagger UI). A prebuilt frontend is served from `src/main/resources/static`.

## Commands

On Windows use `gradlew.bat` (or `./gradlew` from Git Bash).

```bash
./gradlew build                 # compile + test
./gradlew bootRun               # run the app (needs PostgreSQL, see below)
./gradlew test                  # all tests
./gradlew test --tests "com.sprint.mission.discodeit.DiscodeitApplicationTests"            # single class
./gradlew test --tests "com.sprint.mission.discodeit.DiscodeitApplicationTests.contextLoads" # single method
```

There is no linter configured. The only test is a `@SpringBootTest` context-load test, so it also requires a running database.

### Database

- `application.yaml` connects to `jdbc:postgresql://localhost:5432/discodeit` (user `discodeit_user`).
- The schema lives in `src/main/resources/schema.sql`. Neither `spring.sql.init.mode` nor `ddl-auto` is set, so with PostgreSQL Spring does **not** apply it automatically. When you change entities, update `schema.sql` by hand and apply it to the DB.
- Hibernate SQL and bind parameters are logged (`org.hibernate.SQL: DEBUG`, `org.hibernate.orm.jdbc.bind: TRACE`). Use this output to check query counts and N+1 behavior.
- `spring.jpa.open-in-view: false`: lazy associations must be loaded inside the service transaction. They cannot be loaded in controllers or during serialization.

## Architecture

Layered: `controller` → `service` (interfaces) / `service/basic` (`Basic*Service` implementations) → `repository` (Spring Data JPA) → `entity`. Controllers return DTOs from `dto/<domain>`, and the conversion is done by MapStruct mappers in `mapper`.

- **Entities**: `BaseEntity` (UUID id via `GenerationType.UUID` and `@CreatedDate createdAt`) and `BaseUpdatableEntity` (`@LastModifiedDate updatedAt`). Auditing is enabled by `@EnableJpaAuditing` on `DiscodeitApplication`. Domain entities: `User` ↔ `UserStatus` (bidirectional, 1:1), `Channel` (`PUBLIC`/`PRIVATE`), `Message`, `ReadStatus`, `BinaryContent`.
- **Transactions** belong in the service layer. Writes use `@Transactional` and reads use `@Transactional(readOnly = true)`.
- **N+1 avoidance** is a core goal of this mission (see README). List queries load associations up front with `@EntityGraph` or fetch-join repository methods, for example `MessageRepository.findAllByChannelId(..)` and `UserRepository.findAllWithProfileAndUserStatus()`. Keep this pattern when you add list endpoints.
- **Message pagination is cursor-based**: the repository returns `Slice`, and `PageResponseMapper` turns it into `PageResponse` with `nextCursor`. For frontend compatibility, the cursor goes over the wire as one string `"<Instant>|<UUID>"`, and `MessageController` splits it into `(cursor, cursorId)`.
- **Binary files**: `BinaryContent` rows in the DB hold only metadata. The bytes are stored through the `BinaryContentStorage` interface. The only implementation is `LocalBinaryContentStorage` (`@ConditionalOnProperty discodeit.storage.type=local`), which writes files named by the BinaryContent UUID under `discodeit.storage.local.root-path` (`./data/files`). Because file I/O is not transactional, services keep the files consistent with the DB through `TransactionSynchronizationManager.registerSynchronization`:
  - delete a newly written file in `afterCompletion` when the status is `STATUS_ROLLED_BACK`
  - delete a replaced or removed file only in `afterCommit`
  - `BasicUserService` shows the pattern.
- **Online status** is computed from `UserStatus.lastActiveAt`. Mappers call `userStatus.updateOnlineStatus()` before reading `isOnline()`. See the `@Named("resolvedOnlineStatus")` method in `UserMapper`.
- **Errors**: each domain throws its own exception from `exception/<domain>`, and `GlobalExceptionHandler` maps it to an HTTP status with a plain-text message body. When you add a new exception type, register it there.
- **Validation**: Bean Validation is applied to request DTOs. The custom constraints `@Username` and `@Password` live in `validation`.
- **API docs**: controllers carry `@Tag` and `@Operation` annotations, and the OpenAPI info is defined on `DiscodeitApplication`.

## Conventions

- Code comments, exception messages, and commit messages are in Korean.
- Commits follow `type: 설명` (`feat`, `fix`, `refactor`, …).
