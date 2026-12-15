# Windwalker 4.0, 4.1, and 4.2 differences

Use these notes to choose compatible patterns, not to assume every project adopted every change. The 4.1 and 4.2 upgrade articles explicitly allow an initial package upgrade that retains older code; frontend modernization is a separate step.

## Version and upgrade boundaries

| Area | 4.0 → 4.1 | 4.1 → 4.2 |
| --- | --- | --- |
| PHP | The 4.1 upgrade guide sets `require.php` to `>=8.2` and Composer `config.platform.php` to `8.2.0`. Older 4.0 projects may pin platform PHP 8.0. | The 4.2 guide sets `require.php` to `>=8.4.6` and platform PHP to `8.4.6`; check the actual runtime too. Property hooks need PHP 8.4. |
| Configuration | Error handler keys use `ApplicationInterface::CLIENT_WEB->name` and `CLIENT_CONSOLE->name`. | Application configuration files move to `.config.php`, including `etc/di.config.php` and files in `etc/conf`; update explicit includes. Preserve and rename customized package configs as needed. |
| Adoption | Native enums, TypeScript, and new form styles can be adopted separately from the basic upgrade. | Basic upgrade can retain old PHP styles and JS flow; the full upgrade converts additional PHP and frontend code. |

These are upgrade-guide targets, not proof of the minimum requirement of every individual package release. Inspect the relevant manifests and lockfiles. Do not delete or overwrite project configuration merely to follow a migration example.

## PHP, ORM, and application behavior

### 4.0 and 4.1

- Older entities commonly use protected properties and getters/setters. With PHP 8.2, older entities, data objects, or value objects that actually rely on dynamic properties may need `#[\AllowDynamicProperties]`; inspect the class and avoid duplicate attributes.
- 4.1 introduces native PHP enums as the preferred direction, but a basic upgrade can retain older enum code. A full conversion changes `Enum::FOO()` and `->equals()` to native cases and appropriate comparisons; preserve construction and default-value semantics, and review each usage rather than doing unchecked regex replacement.
- 4.1 ORM accepts an entity object directly in `createOne()`, `updateOne()`, and `saveOne()`. Query `mustGet()` and `mustGetResult()` throw when not found; `increment()` and `decrement()` update numeric fields.
- A missing joined entity in 4.1's automatically grouped ORM result is `null`, rather than a collection of null values. Check callers and use `ORM::toEntityOrNull()` where appropriate.
- 4.1 supports `#[Service]` for cached services; the source advises against applying it to repositories that should be recreated. Attribute-based form definitions use `#[FormDefine]`, optionally with `#[Fieldset]` and `#[NS]`.
- Unicorn 4.1 includes soft deletion, but reads must still exclude deleted records where appropriate. `ListSelector` defaults to 30 when no limit is set. Simple pagination avoids fetching a total.

### 4.2

- New-style entities use public properties and PHP 8.4 property hooks instead of explicit getters/setters. `build:entity ... -k` generates hooks. Legacy getters/setters can remain after a basic upgrade; when converting, preserve validation, casts, side effects, chaining, template uses, and `isXxx()` methods. Do not assume every method maps directly to a property.
- Value objects can use `RecordTrait`, constructor properties, and hooks. Their conversion is manual and depends on their existing behavior. Event accessors can likewise become properties; preserve references where required.
- `#[JsonNoSerialize]` excludes a field from JSON serialization. ORM `find*` conditions support camelCase-to-snake_case conversion. `ORMOptions` supports options such as `forUpdate`; verify the installed method signature.
- `createBulk()` performs a bulk insert and does not return generated IDs; use only when its behavior fits the operation. Optimistic locking uses `modified` by default, or a single field marked `#[OptimisticLock]`; account for update conflicts. Use `#[Transaction]` only when an entire controller action is an appropriate transaction boundary; keep slow external calls outside database transactions.
- New migration/seeder object style is optional during a basic upgrade. In a full conversion, preserve operations and data, update seeder filenames and references, and check `outCounting()` → `printCounting()`. Do not replace historical migrations without assessing existing deployments.
- Tagged services can be retrieved with `$container->get(Service::class, tag: 'name')` or injected with `#[Inject(tag: 'name')]`. Request attributes include `#[Input]`, `#[InputCompact]`, `#[Assert]`, and `#[Filter]`; retain validation and authorization.
- `response()->redirect()` is restricted to the site's URLs; use `redirectOutside()` only for a trusted external destination. Navigator `self()` and `back()` no longer carry arbitrary query parameters; explicitly allow required keys with `allowQuery()`.
- Queue adds `JobController`, middleware, backoff, and enqueuers. Generated enums use `EnumRichInterface` and `EnumRichTrait`; confirm support before converting existing enums.
- Other changes include `BrowserNext`, `show(..., depth(n))`, `APP_VERBOSITY`, and the mail body builder. Verify behavior and exact APIs in the installed version.

## Frontend: identify the actual flow

- **4.0 / 4.1 legacy flow:** Fusion with `fusionfile.mjs`, legacy Unicorn globals such as `u.$ui`, and JS or TS depending on the project. 4.1 adds TypeScript tooling and `webpackBundle()` / `webpackVueBundle()`; an existing JS build can continue without conversion.
- **4.2 basic upgrade:** PHP can be upgraded while keeping the legacy frontend. The upgrade article says to keep Luna at `2.1.*` and related packages on compatible existing minor versions if retaining that flow. Confirm actual constraints rather than upgrading all frontend packages indiscriminately.
- **4.2 Next flow:** Fusion Next uses Vite and ES modules; Unicorn Next uses imports such as `slideUp` from `@windwalker-io/unicorn-next`. Asset entries move to `@vite/` paths, and Blade `data-macro` scripts/styles can be compiled by the bundler. `useLegacy()` supports many old Unicorn calls but does not guarantee custom JS, Vue, external packages, or Bootstrap integrations work unchanged.
- Migrating the JS flow also affects Luna, the admin theme, build scripts, `fusionfile.ts`, `vite.config.ts`, asset configuration, middleware, and vendor installation. The source requires Luna 2.2+ and Nexus instead of Skote, but mentions both Nexus 1.1 and 1.2; resolve the compatible version from actual package constraints and release documentation. Preserve customized build logic and test both front and admin.
- For Vite, prefer supported package imports over browser-only `@vendor` paths; the upgrade guide offers `~vendor` or an alias as transitional alternatives. SCSS imports previously using `./node_modules/...` may need package paths or configured load paths.

## Sources

- [Windwalker 4.1 release notes](https://lyrasoft.atlassian.net/wiki/spaces/Windwalker/blog/2023/11/08/1775599618/Windwalker+4.1)
- [Windwalker 4.0 → 4.1 upgrade](https://lyrasoft.atlassian.net/wiki/spaces/Windwalker/blog/2023/07/10/1751678978/Windwalker+4.0+4.1)
- [Windwalker 4.2 release notes](https://lyrasoft.atlassian.net/wiki/spaces/Windwalker/blog/2025/10/15/2165604354/Windwalker+4.2)
- [Windwalker 4.1 → 4.2 upgrade](https://lyrasoft.atlassian.net/wiki/spaces/Windwalker/blog/2025/08/22/2120777731/Windwalker+4.1+4.2)
