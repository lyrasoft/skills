# CSS / SCSS Structure and Organization

- Bootstrap 5 SCSS guidance: `../styling/bootstrap-scss.md`

## Main entry: main.scss

Load `main.scss` on every page in this order: variables → bootstrap → base → components → layout → pages.

The basic structure is:

```scss
// Good: variables → Bootstrap → project styles
@import "variables";
@import "bootstrap/scss/bootstrap";

@import "base/base";
// more..

@import "components/card";
// more..

@import "layout/header";
// more..

@import "pages/about";
// more..
```

Build commands:

```
yarn build
yarn dev # Watch for changes
```

## Directory structure

- `base/`: foundational project styles
- `components/`: reusable component styles
- `layout/`: layout styles
- `pages/`: styles for each page

### Recommended file organization

- Place global styles such as `:root`, `html`, and `body` in `base/base.scss`.
- Place Bootstrap variables, custom global variables, and design tokens in `_variables.scss`; do not create a separate file for them.
- Place both overridden and custom components in `components/`.
- Place extended Bootstrap styles with their respective components in `components/`; do not create a separate `_extended.scss` file.

## Page wrappers

Windwalker View generates body classes for each page. Use the page's body class to scope its styles and avoid affecting other pages.

Example body classes for a frontend page: `stage-front module-front-article view-article-list layout-article-list h-no-transition env-env`.

- See the View body class rules: <https://windwalker.io/documentation/framework/core-concepts/views/views.md#body-classes>
- SCSS files are not automatically scoped to body classes; add the wrapper in each file yourself.
  - MVC `assets/xxx.scss` files usually have an automatically generated `.view-xxx` wrapper.
- Do not use a body class as a BEM block, or it cannot be reused across pages:
  - MVC views usually use a `.view-*` class as the wrapper.
  - Static pages, or initial layouts placed directly in a page, use `.view-page.layout-*` as the wrapper.

Wrapper syntax:

```scss
.view-home {
  // Banner
  .l-banner {
    &--style1 {
      background: $primary;
    }

    &__title {
      // ...
    }
  }

  // Sections
  .l-section {
    // Shared style
    margin: 3rem 0;

    &__title {
      // ...
    }
  }

  .l-section--features {
    // Per-section style
  }
}
```

Bad/Good examples:

```scss
// Bad: the page class affects the whole page, and inner BEM elements cannot be reused across pages
.view-article {
  padding: 3rem; // <-- Do not add styles to the top-level wrapper
  &__header {} // <-- Do not treat the top-level wrapper as a BEM block
  &__title {}
}

// OK: there is a wrapper, but inner names are still tied to the page and are difficult to reuse across pages
.view-article {
  .article-page {
    padding: 3rem;
    .article-page-title {}
  }
}

// Good: the wrapper provides an independent scope, and inner block names are not tied to the page, so they can be reused
.view-article {
  .article-page {
    padding: 3rem;
    background: white;

    .page-header {}
    .page-title {}
    .page-body {}
  }
}
```

## Class Naming and Organization

### Put the adjective last when there are many style variants

For example, use `card-shadow` and `card-rounded` rather than `shadow-card` and `rounded-card`.

### Consider `h-*` classes for additional style controls

For example, use `.card.h-shadow` and `.card.h-rounded` rather than `.card.card-shadow` and `.card.card-rounded`.

### Prefer composition class names

For example, `.btn.btn-article-cta` inherits the existing `.btn` styles, rather than redefining those styles in a standalone `.btn-article-cta` class.

### Prefer extending Bootstrap utilities for global styles

For example, use `.rounded-1|2|3|4|5` and `.shadow-lg|xl|xxl` instead of defining `.h-shadow-xxl` yourself, to avoid duplicate maintenance.

## Original sources

(Use Atlassian MCP)

- <https://simular-outsourcing.atlassian.net/wiki/x/YQEN>
