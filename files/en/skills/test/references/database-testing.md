# Database testing

Guidelines for tests that access a real `DatabaseAdapter` or ORM, such as Repository CRUD methods
(`save`, `getItem`, `mustGetItem`, `delete`).

The project depends on `windwalker/core`, so its traits can be used directly in unicorn tests.

## Strategy selection

| Need | Use |
| --- | --- |
| Pure logic, no database needed | Mocks/stubs (`createStub()` / `createMock()`) |
| Behavior specific to a dialect (MySQL/PostgreSQL) | Core's `DatabaseTestTrait` with a dedicated DSN |
| Real SQL/ORM behavior, no host app or DSN needed | (SQLite `:memory:`) |

SQLite is not fully equivalent to MySQL or PostgreSQL. When a test depends on dialect-specific SQL or DDL,
use an external DBMS.

## DBMS tests

Applicable in most cases where tests need a real database connection and must test dialect-specific SQL behavior. The configured database may be dropped and recreated for each test case.

Use `Windwalker\Core\Testing\Traits\DatabaseTestTrait` as the database test trait.

Rules:

- Use a dedicated, disposable database. Never use a shared, staging, or production database.
- Configure the DSN through `WINDWALKER_TEST_DB_DSN_*` in `phpunit.xml`. Keep it commented out by default
  so the test suite remains opt-in.
- Never run database test suites against the same database in parallel.
- When testing in a worktree or when multiple sub-agents run tests concurrently, each agent must append a random suffix to the database name to avoid conflicts. Do not use sequential numbers as suffixes. Drop the database when testing is complete.
- Because `DatabaseTestTrait` extends `ServiceAwareTestTrait`, it can also use `make()` to create service instances.

### In-memory tests (pure logic)

- Applicable to pure logical operations without special SQL features (such as MySQL's `ON DUPLICATE KEY UPDATE` or PostgreSQL's `RETURNING`), or schema-changing migrations.
- Use `DatabaseTestTrait` with `getDbDsn()` to return `sqlite::memory:` and create an in-memory database connection. Use `AutoMigrate` to rebuild tables or override `prepareTablesBeforeClass()` to create tables.
- When using SQLite, still avoid hand-written SQL and use the ORM, Query Builder, or Table Schema manager instead.

### Preparing database content

- Add `#[AutoMigrate]` to a test class or an individual method to force migrations to refresh and ensure that the database schema is current.
  - During testing, migrations run lazily only the first time a location with `#[AutoMigrate]` is reached.
  - If `#[AutoMigrate]` is present but you want to use your own migration logic, override `runMigrations()`.
- If `#[AutoMigrate]` is not present, override `clearTables()` to clear table contents.
  ```php
  protected function clearTables(): void
  {
      static::truncateTables(
          Flower::class,
          Mountain::class,
      );
  }
  ```
- Override `prepareTablesBeforeClass()` to create or adjust tables before testing.
- Override `prepareFixtures()` to prepare test data before testing.
- To rerun migrations manually, use `TestDatabaseFixtures::reset([$dsn])`.

## Mock-based tests

Mock-based tests should go in the `Unit` test suite. Use `createStub()` when only return values are needed; use `createMock()` with `expects()` to verify interactions. In PHPUnit 13 and later, `->with()` must follow `->expects(...)`, and `createStub()` does not support `->with()`.

## Related documentation

- [Testing](https://windwalker.io/documentation/framework/services/testing.md)
- [Database testing](https://windwalker.io/documentation/components/test/database.md)
- [Repository](https://windwalker.io/documentation/unicorn/services/repository.md)
- [Getting started with databases](https://windwalker.io/documentation/framework/services/database/getting-started.md)
- [Test component](https://windwalker.io/documentation/components/test/index.md)
