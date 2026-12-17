# CSS / SCSS Code Style

## 前言

LYRASOFT SCSS 相關編碼風格遵循 [AirBnb CSS/Sass Styleguide](https://github.com/airbnb/css)

以下則針對 Airbnb 規範補充更多額外建議。

## 語法與格式

- CSS, SASS, LESS 所有檔案統一之縮排為 2 spaces。
- 但寫在 HTML 或 PHP 內的可接受 4 spaces。
- 每個區塊都必須換行宣告，避免單行寫法: `.example {color: #000; visibility: hidden;}`
- 各個選擇器皆獨立在自己的一行，最後一個選擇器與左大括號位於同一行：
    ```css
    .foo, 
    .foo-bar,
    .baz {
      display: block;
    }
    ```
- 跨瀏覽器引擎的的前綴字宣告，可對齊屬性名：
    ```css
    .foo {
      -webkit-border-radius: 3px;
         -moz-border-radius: 3px;
              border-radius: 3px;
    }
    ```

- HEX 值應該使用小寫並以最小縮寫宣告，例: `#eee`
- 零值不應該使用單位。

## SCSS 風格

基本 SCSS 規範遵循 Airbnb 建議，不過我們可以允許 4-5 層的嵌套。

通常第一層為元件入口選擇器，我們把一整個需要獨立風格的區塊稱為元件 (component)，所有它的樣式都要被包在裡面:

```scss
header.main-header {
  // ...
}

section.feature {
  // ...
}
```

元件入口內的 class 與元素選擇器最高三層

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

後續的選擇器僅使用偽類選擇器 (`::`) 或 `&`選擇器來更改不同狀態下的樣式，這邊達到第四層，通常就不要再深下去了。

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

### 原始文件

(請使用 Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/OABXbg>
