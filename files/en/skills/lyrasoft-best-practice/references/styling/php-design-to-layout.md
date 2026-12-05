# Turning a Design into a Page Layout

## Scope

- This guide uses PHP / Windwalker / Bootstrap / Blade layout implementation as its example.
- It also applies to local single-page Vue + Bootstrap layouts.
- It does not cover complete Vue applications such as Nuxt or Vue SPAs.

## References

- Using Bootstrap SCSS and utility classes correctly: `./bootstrap-scss.md`
- CSS / SCSS organization guidelines: `./../organizing/css-scss-organizing.md`

## Basic structure

For Windwalker projects:

- Blade templates
  - Shared templates, including page frames and components, are under `/views`.
    - Frontend layouts, including body, header, footer, and layout, are under `/views/global`.
  - MVC page templates are under `/src/Module/{Stage}/{Subject}/views`; do not put initial layout implementation files here.
  - Static pages are under `/views/front/page/{aaa/bbb}` and map to the URL `page/{aaa/bbb}`.
    - `/views/front/page/theme/` is protected and only accessible with `dev.php/` enabled; it is commonly used for initial layout implementation files.
- CSS / SCSS files
  - Shared CSS / SCSS files, including component and layout styles, are under `/resources/assets/scss`.
  - MVC page CSS / SCSS files are under `/src/Module/{Stage}/{Subject}/assets/`.
  - Static pages do not have their own assets directory. Consider using a Blade macro or placing styles under `/assets/scss/front/page/`.
- Images
  - Store image files, including component and layout images, under `/resources/assets/images`.
  - Organize them into subdirectories by page or MVC structure:
    - Frontend pages: `/resources/assets/images/front/{aaa/bbb}/`
    - Backend pages: `/resources/assets/images/admin/{aaa/bbb}/`
    - Shared images such as icons and logos: `/resources/assets/images/global/`
  - Use `$asset->path('~/images/...')` to get the correct image path. See `../../../windwalker/references/knowledge/frontend-and-assets.md`.

## Workflow

- The user provides a Figma design for a page to implement.
- Use the project's existing `design-system` page to identify available components and shared styles in its SCSS files.
- Implement the page from the design as a Blade template in the correct location, and write its styles in an SCSS file.
- Extract images into suitable locations and give them descriptive names; do not use random codes.

## Cautions

### CSS/JS

- Do not put global JavaScript code in `main.ts`; place it under `resources/assets/src/{front|admin}` and import it as needed.
- TypeScript for an MVC page can go in that page's `assets` directory.
- For a static page, short TypeScript snippets can go in a Blade macro; longer code or code that needs reuse can go under `resources/assets/src/{front|admin}`.
- Import third-party packages normally in the page; Vite will handle compilation. Add types under `resources/assets/src/types` as needed.
- For CSS class naming and organization, see [CSS / SCSS Best Practices: Class Naming and Organization](../organizing/css-scss-organizing.md#class-naming-and-organization).

### Design System compliance

- Prefer dedicated components provided by the Design System, and extend their styles to meet page requirements.
- Avoid changing Design System components or overriding them globally unless necessary. Ask the user if unsure.
- If you find an obvious Design System issue, report it to the user and wait for confirmation before making changes or filing an issue.
- For styles or components not covered by the Design System, first implement them within the page scope. Ask the user whether they should be added to the Design System as dedicated components.

## Validation

- After implementation, run E2E tests to check for broken layouts or deviations from the design.
- If the task includes responsive or mobile layouts, check the page at the relevant viewport widths.
- Confirm that styles follow the Design System, do not override existing component styles, and reuse or extend its dedicated components correctly.

## References

- Blade macros: <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
- Windwalker JavaScript flow: <https://windwalker.io/documentation/framework/frontend/javascript.md>
- Unicorn JavaScript flow: <https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md>
