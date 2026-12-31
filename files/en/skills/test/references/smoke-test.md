# Smoke Test and Scratch Test

## Applicability

- Purpose: smoke tests outside unit tests, or temporary executables for verifying application/package behavior.
- Use when the host application's runtime or services are needed.
- For PHPUnit writing and coverage rules, see the testing guidance.

## Scratch Test temporary files

- Location: the repository's `tmp/` directory (do not place them in the root or `www/`), and ensure they are not tracked by git.
- Filename: use the task name as a subdirectory and a unique filename, such as `tmp/xxx/smoke-schedule.php`.
- Cleanup: delete only the files created for this check; do not empty the entire `tmp/` directory.

## Command-line programs

- A Windwalker Command program can be created to run temporary tests or data transformations.
- Command list: `php windwalker g command {CommandName}`
- Generator help: `--about` (do not use `-h`, which shows the outer generator's help).
- Commands default to `src/Command/`; `--ns` changes only the namespace, and `--dir` changes the output directory.
- Auto-register: `--auto-register <name>` writes to `resources/registry/commands.php`.
- For non-interactive execution, add `--no-interaction`.
- Avoid using `--force` to overwrite an existing command.
- Generated commands implement `CommandInterface`; `execute()` receives `IOInterface`; return `0` on success.
- Cleanup: delete the generated class and its registration entry; do not delete `resources/registry/commands.php`.

## Custom scripts

- Definition: `resources/registry/scripts.php` (loaded by `etc/app/console.config.php`).
- List: `php windwalker run`.
- Execute: `php windwalker run <scriptName>`.
- Read the definition before execution; `preparedev` resets migrations and imports seed data.
- Prefer an existing entry point for one-off checks. If necessary, temporarily register a unique name and remove only that entry afterward.

## REPL and PHP execution (`exec`)

- Commands: `php windwalker exec` (PsySH), `--code '<expr>'`, `<path>` (file mode).
- Available variables: `$app` (application), `$io` (console input/output).
- Services and configuration: `$app->service(...)`, `$app->config(...)`, `$app->path(...)`.
- File mode: pass the path as a positional argument, not `--file`; start PHP files with `<?php` and `declare(strict_types=1);`; do not restart the application inside the file.
- Known issue: file mode in `src/Core/Command/ReplCommand.php` includes an undefined `$real`; do not use it as a verification method until fixed.
- `--code` evaluates an expression first and then retries it as a statement if evaluation fails, which may execute it twice. For checks that write data or require controlled error handling, use a command instead.

## Runtime boundaries

- Use for real services and environments of the host application, not PHPUnit fixtures.
- The database, queue, and external services must be available; confirm the target environment before writing data.
- Do not reset or import database seeds without authorization.
- The console is not a web request; `src/Console/Application.php` does not enable the web simulator by default.
- For HTTP, routing, session, or other state, use the correct web entry point.
- Define success and failure conditions before the check; use bounded, non-interactive commands with explicit exit codes.
- Output or dumps alone are not sufficient evidence of success.
- For persistent workers or servers, limit the execution time, stop only the process started for this check, and clean up temporary files, registry entries, and artifacts.
- Clearly report missing prerequisites or incomplete checks; do not present them as passing.
- Smoke tests supplement PHPUnit but cannot replace it; package regression tests belong in the package's test suite.

## Web and rendering smoke tests

- Applicability: real HTTP requests, request-scoped services, or rendered HTML are needed.
- Temporary components: controller and route; add middleware only when the behavior belongs to the request pipeline.
- Place components in normal application locations so they participate in autoloading and routing (they may appear in git status).
- This refers to static HTML rendering tests. For E2E testing, see `e2e-testing.md`.

Generator help:

- `php windwalker g controller --about`, `g middleware --about`, `g view --about`
- Controllers default to `src/Module/` and `App\Module`; a stage-qualified name (such as `'Front\Smoke\SmokeController'`) avoids the stage prompt.
- Middleware defaults to `src/Middleware/` and `App\Middleware`.
- Generated files are not registered in the request pipeline.

Route registration:

- Refer to adjacent route definitions; `routes/main.route.php` loads frontend and backend groups.
- Frontend: `routes/front/*.php`, `routes/custom/front/*.route.php`
- Backend: `routes/admin/*.php`, `routes/custom/admin/*.route.php` (URL prefix `/admin`)
- Example: place `$router->get('smoke_check', '/__smoke-check')->handler(SmokeController::class);` in `routes/front/`.
- View model: `->view(...)`; refer to `src/Module/Front/Home/HomeView.php` (`#[ViewModel]`, `#[ViewPrepare]`, module-level layout).
- Probe middleware: `->middleware(SmokeProbeMiddleware::class)`
- Before routing: inspect `middlewares` and merged configuration in `etc/app/main.config.php`; preserve `RoutingMiddleware`.

Verify real requests:

- Start the server on an explicit port (see the CLI guide), then use an HTTP client or browser to make the request.
- Normal entry point: web entry; development mode: `/dev.php` (which includes `www/index.php`).
- Check HTTP status, headers, and content.
- Inspect before following redirects: URL normalization, maintenance mode, locale, and backend authentication may intercept the request early.
- Frontend middleware loads configuration and assets and may require a database and frontend assets.
- Do not bypass authentication or CSRF protection just to obtain a passing result.
- When JavaScript or CSS dependencies are involved, inspect browser console and network errors instead.

Cleanup and safety:

- Keep endpoints local-only and short-lived.
- Do not expose secrets, arbitrary code execution, or destructive operations through endpoints.
- Remove the controller, middleware, route, view/layout, and generated assets or registration entries.
- Preserve unrelated files and stop only the server process started for this check.

## Related documentation

- [Basic console commands](https://windwalker.io/documentation/framework/console/basic-commands.md)
- [Console server command (`server`)](https://windwalker.io/documentation/framework/console/commands/server.md)
- [Running code (`exec` / `run`)](https://windwalker.io/documentation/framework/console/commands/running-code.md)
- [Code Generator](https://windwalker.io/documentation/framework/console/commands/code-generator.md)
- [Request lifecycle](https://windwalker.io/documentation/framework/core-concepts/applications/request-lifecycle.md)
- [Middleware](https://windwalker.io/documentation/framework/core-concepts/http-routing/middleware.md)
- [Routing](https://windwalker.io/documentation/framework/core-concepts/http-routing/routing.md)
- [Testing services](https://windwalker.io/documentation/framework/services/testing.md)
