---
name: windwalker-4-legacy
description: Work with Windwalker 4.0, 4.1, and 4.2 projects; identify version-specific PHP, ORM, configuration, and frontend differences and assess upgrade compatibility.
---

# Skill: windwalker-4.x-legacy

## When to use

- Developing, fixing, or reviewing a Windwalker 4.0, 4.1, or 4.2 project.
- Comparing those versions or planning or performing a 4.0 → 4.1 or 4.1 → 4.2 upgrade.
- Working on a 4.2 project that retains legacy PHP or frontend conventions.

## Workflow

1. Establish the installed Windwalker and related package versions from `composer.lock`, `composer.json`, and, where relevant, `package.json` and its lockfile. Check the actual PHP runtime and Composer platform separately; a constraint alone does not establish the installed version.
2. Inspect the affected project's existing entities, configuration, templates, and build setup. PHP, package, and frontend migrations can be at different stages; do not infer one from another.
3. Read the `./references/version-differences.md`. Check the linked source documents and installed package code or version-matched documentation for task-specific details.
4. Follow the existing project's supported conventions. Do not introduce PHP 8.4 syntax, 4.2-only APIs, or the Vite/Unicorn Next workflow into an older or partially upgraded project without confirming compatibility.
5. Only migrate the scope requested. A package upgrade, frontend migration, and conversion of entities, enums, migrations, or seeders are separate decisions. Preserve custom configuration and behavior; inspect and preview replacements rather than applying bulk changes blindly.
6. Validate the affected behavior with the project's available tests and checks. For an upgrade, check dependency resolution, configuration loading, representative PHP paths, asset builds, and affected UI behavior as applicable.

## Scope

This is a version-aware guide, not a complete migration recipe. The linked upgrade articles are historical guidance; reconcile them with the installed versions, current project requirements, and package documentation before acting. If the version or migration state is unclear, inspect further or state the uncertainty rather than guessing.
