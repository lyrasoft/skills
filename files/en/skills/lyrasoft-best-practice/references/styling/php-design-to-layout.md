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
  - MVC page templates are under `/src/Module/{Stage}/{Subject}/views`; do not place initial layout files here when the MVC has not yet been created.
  - Static pages are under `/views/front/page/{aaa/bbb}` and map to the URL `page/{aaa/bbb}`.
    - `/views/front/page/theme/` is protected and only accessible with `dev.php/` enabled; use it for initial layout files when the MVC has not yet been created.
  - Home has its own MVC from the start, so put its initial layout implementation directly in the MVC.
  - If the user requests an initial layout but the corresponding MVC already exists, ask where to place the files.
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

## Task variants

### Headers and footers

- Use `l-main-header` and `l-main-footer` as wrapper classes for headers and footers.
- For hover dropdowns or mobile offcanvas menus, refer to the [Luna menu quick reference](https://lyrasoft.atlassian.net/wiki/spaces/Windwalker/pages/1632075786/Luna).

### Banners and heroes

- We usually use Swiper for banner carousels. Unless the user requests it, do not add Swiper; implement a static layout first.
- Use `l-banner` or `l-hero` as the wrapper class, and add `l-banner--{name}` or `l-hero--{name}` as needed to distinguish styles or page-specific requirements.
- Use BEM names such as `__title`, `__content`, and `__image` for inner elements to make them easier to maintain.

### Landing pages and home pages

- Marketing pages that showcase features usually contain multiple sections.
- Prefer wrapping each section in a `<section>` and naming it `l-section l-section--{name}` for maintainability. If section styles differ between pages, customize the section naming.
- Wrap section headings in a `<header>`.
- Wrap section content in `<div class="l-section__content">` to make it easier to maintain.

### Content list pages

- Lists for articles, news, blogs, FAQs, products, and similar content usually contain multiple items.
- Wrap each item in an `<article>` and use `<aside>` for metadata or related content to improve SEO and readability.
- Wrap the entire list in a `<section>`.
- Add microdata / schema.org markup where appropriate.

### Content detail pages

- Article, news, blog, FAQ, and about pages usually have a single main content section.
- Prefer wrapping the content in an `<article>` and use `<aside>` for metadata or related content to improve SEO and readability.
- Add microdata / schema.org markup where appropriate.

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
