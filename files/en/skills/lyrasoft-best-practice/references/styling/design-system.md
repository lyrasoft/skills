# Design System Implementation Standards

The Design System page is the first required step before implementing layouts; it establishes the styles to use in subsequent implementation.

## Steps

### Prepare the template file

- Find the layout examples in the standard template:
  - PHP: <https://raw.githubusercontent.com/lyrasoft/outsource-layout-template/refs/heads/main/entries/design-system.blade.php>
  - Vue: <https://raw.githubusercontent.com/lyrasoft/outsource-layout-template/refs/heads/main/resources/vue/DesignSystem.vue> (the Vue version is not currently preferred)
- Place the file at `views/front/page/theme/design-system.blade.php`.
  - The `theme` directory is protected. Open it at `/dev.php/page/theme/design-design`.
- Make this page the first item in the main menu; if that is not possible, put it in the Footer.
- See the Static Page documentation: <https://windwalker.io/documentation/luna/content-management/page.md#static-page>

### Write the styles

Adjust component styles to match the Figma Design System, and ensure the following are true at handoff:

- Use Bootstrap 5 SCSS variables: `./bootstrap-scss.md`.
  - For dark-mode layouts, see `./bootstrap-dark-mode.md`.
- Do not change the Design System layout.
- Leave unmodified components exactly as they are; do not remove or move them.
- Add project-specific components in a new section at the bottom.

## Cautions

### CSS/JS

- If Design System components need new TypeScript scripts or global JavaScript code, do not add them to `main.ts`.
  - For short scripts, embed them in a Blade macro.
  - Place longer scripts under `resources/assets/src/{front|admin}` and import them as needed.
- For CSS class naming and organization, see [CSS / SCSS Best Practices: Class Naming and Organization](../organizing/css-scss-organizing.md#class-naming-and-organization).

### Layout and components

```text
Bad: Make the layout look nicer and remove unused components
Good: Keep the original layout and modify only components covered by the design
```

**Why?** Future team members need to see which components have been handled and which have not. Changing the layout invalidates that assessment.

```text
Bad: Delete or rewrite unmodified BS components
Good: Keep unmodified BS components exactly where they are; if they break, the SCSS was changed incorrectly
```

**Why?** A website may have a second or third phase of changes; removing components causes rework.

```text
Bad: Directly override Bootstrap component styles or delete existing BS components
Good: Inherit and modify additional styles (see the link above); create a separate section for project-specific components
```

## Validation

- Report missing or conflicting styles at handoff, including:
  - Pagination is not designed.
  - Common states such as hover, focus, active, or disabled are missing for a component.
  - A color has too little contrast to meet WCAG 2.1 AA.
  - Changing a component through variables may break other components.
- When finished, use E2E tests to check for broken components on the page.
- Confirm that new component styles are complete so unstyled HTML does not show through.

## References

- Blade macros: <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
- Frontend JavaScript flow: <https://windwalker.io/documentation/framework/frontend/javascript.md>
- Unicorn JavaScript flow: <https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md>
- Bootstrap 5 documentation (Markdown): <https://github.com/twbs/bootstrap/tree/v5.3.9/site/src/content/docs>
- Full internal documentation index: <https://simular-outsourcing.atlassian.net/wiki/spaces/layout/pages/>
