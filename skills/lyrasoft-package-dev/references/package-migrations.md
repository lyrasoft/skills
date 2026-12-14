# Package Migrations

## Requirements

- Register every schema-change version in the package's `migrate()` method with `PackageMigrator::addDbMigrate()`.
- Point `migrationFiles()` to Windwalker migration entry files (`.php`), not raw SQL files or version directories.
- Store migration entry files under `resources/migrations/` and pass their package paths with `static::path()`.
- Register each migration's affected entities with `checkEntitiesNotOverrides()` when the migration depends on package entities.
- Test migrations against the host application before release.

## Register migrations

```php
use Windwalker\Core\Package\PackageMigrator;

public function migrate(PackageMigrator $migrator): void
{
    $migrator->addDbMigrate('1.0.0')
        ->migrationFiles(
            static::path('resources/migrations/2026010100000001_CreatePortfolio.php')
        )
        ->checkEntitiesNotOverrides(
            Entity\Portfolio::class
        );

    $migrator->addDbMigrate('1.1.0')
        ->migrationFiles(
            static::path('resources/migrations/2026020100000001_AddPortfolioSummary.php')
        )
        ->checkEntitiesNotOverrides(
            Entity\Portfolio::class
        );
}
```

Each referenced PHP file must be a Windwalker migration entry file that returns a
migration instance, typically an anonymous class extending `AbstractMigration`.
`checkEntitiesNotOverrides()` causes Windwalker to skip that version's package
migration when the host application overrides a listed entity. Ensure overridden
entities remain compatible with the schema expected by the package.

## Test migrations

Run the test mode from the host application:

```shell
php windwalker pkg:migrate --test lyrasoft/package-name
```

Test mode simulates the version range and copies applicable migration files to
the host application's `resources/migrations/`.

Do not run `pkg:migrate` without `--test` unless intentionally applying a real
package upgrade. Real mode reads and deletes the `upgrade-tmp` file created by
`composer update`; rerun `composer update` if that file has expired.

## Windwalker Documentation

- [Package Migrations](https://windwalker.io/documentation/framework/packages/package-migration.md)
