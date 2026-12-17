# CSS / SCSS Code Style

## Introduction

LYRASOFT SCSS coding style follows the [Airbnb CSS/Sass Styleguide](https://github.com/airbnb/css).

The guidance below provides additional recommendations beyond the Airbnb rules.

## Syntax and formatting

- Use 2 spaces consistently for indentation in all CSS, SASS, and LESS files.
- Four spaces are acceptable when CSS is written inside HTML or PHP.
- Declare every block across multiple lines and avoid one-line syntax such as `.example {color: #000; visibility: hidden;}`.
- Put each selector on its own line. The final selector and the opening brace may be on the same line:
    ```css
    .foo,
    .foo-bar,
    .baz {
      display: block;
    }
    ```
- For cross-browser vendor prefix declarations, align the property names:
    ```css
    .foo {
      -webkit-border-radius: 3px;
         -moz-border-radius: 3px;
              border-radius: 3px;
    }
    ```

- HEX values should use lowercase letters and the shortest possible shorthand, for example `#eee`.
- Do not add units to zero values.

## SCSS style

Follow the basic SCSS conventions recommended by Airbnb, although nesting of up to 4–5 levels is allowed.

The first level is usually the component entry selector. A section that needs independent styling is called a component, and all of its styles should be wrapped inside the component:

```scss
header.main-header {
  // ...
}

section.feature {
  // ...
}
```

Within a component entry, class and element selectors should be nested no more than three levels deep:

```scss
header.main-header {
  ul.dropdown-menu {
    > li {
      > a {
        // ...
      }
    }
  }
}
```

Subsequent selectors should use only pseudo-class selectors (`::`) or the `&` selector to change styles for different states. The nesting reaches the fourth level here, so it is usually best not to go deeper.

```scss
header.main-header {
  ul.dropdown-menu {
    > li {
      > a {
        &::before {
          // ...
        }

        &:hover {
          // ...
        }

        &.active {
          // ...
        }
      }
    }
  }
}
```

### Original sources

(Use Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/OABXbg>
