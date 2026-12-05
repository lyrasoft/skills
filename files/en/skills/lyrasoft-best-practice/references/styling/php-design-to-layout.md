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
    - See the Blade macro documentation: <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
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
- You may run E2E tests to confirm the layout matches the Figma specifications.
