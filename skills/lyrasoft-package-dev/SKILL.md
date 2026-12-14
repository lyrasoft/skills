---
name: lyrasoft-package-dev
description: Develop and maintain LYRASOFT PHP and Windwalker packages, including package setup, coding tools, tests, releases, and package READMEs.
---

# Skill: lyrasoft-package-dev

## Purpose

Guide development of reusable LYRASOFT packages by combining the standard Windwalker package workflow with LYRASOFT-specific setup and documentation conventions.

## When to use

- Creating or modifying a LYRASOFT Composer package built for Windwalker.
- Setting up package development tools, tests, CI, or release commands.
- Writing or completing a package README when explicitly requested.

## Workflow

1. Follow the [Windwalker package development documentation](https://windwalker.io/documentation/framework/packages/package-development.md) for the standard package structure and behavior.
2. Read `./references/package-develoment.md` for LYRASOFT-specific package setup, coding tools, testing, and release guidance.
3. When adding or changing package database migrations, read `./references/package-migrations.md`.
4. When developing package JavaScript, read `./references/package-js.md`.
5. When a README is explicitly requested, read `./references/package-readme.md` and use `./assets/packages/README.md` as the package README template.
6. Adapt all setup, commands, paths, and README sections to the actual package; do not describe files or features that do not exist.

## Scope

This skill covers reusable LYRASOFT package development. It does not replace project-specific instructions or the framework's authoritative documentation.

## Verification

- Confirm package metadata, paths, and commands match the project.
- Run the relevant coding-style checks and tests after changes.
- For README work, follow the reference's verification checklist and remove template directives and placeholders.
