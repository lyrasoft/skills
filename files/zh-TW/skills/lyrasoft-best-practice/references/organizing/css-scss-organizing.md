# CSS / SCSS Best Practice

- 使用 Bootstrap 5 作為基底，並用 SCSS 改寫變數後重新編譯，不引入原始 CSS 再大量覆蓋。
- 使用良好的 flex 結構編寫 HTML。

## 覆蓋 Bootstrap

```scss
// Bad: 直接覆蓋元件樣式，且色碼寫死
.btn-primary {
  background: #FF6666;
  border: 1px solid #FF6666;
  border-radius: 8px;
}

// Good: 在 _variables.scss 覆蓋 Bootstrap 變數
$primary: #355B81;
$btn-border-radius: 8px;

// Good: 變數無法調整、且確定全站共用的樣式才覆蓋
.btn {
  transition: ...;
}

// OK: 元件內少量覆蓋，沒有明顯錯誤，但仍建議優先改變數
.btn-primary {
  background: #355B81;
}
```

詳細說明: `../styling/bootstrap-scss.md`

## 主要入口

所有頁面會統一載入 `main.scss`，順序為 variables → bootstrap → base → components → layout → pages。

基礎結構如下

```scss
// Good: 變數 → Bootstrap → 專案樣式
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

編譯指令：

```
yarn build
yarn dev # 監聽修改
```

## 目錄結構

- `base/`：專案基礎樣式
- `components/`：可重複使用的元件樣式
- `layout/`：版面樣式
- `pages/`：每個頁面的樣式

## 頁面包覆

由於 Windwalker View 會依照頁面產生 body class，可以依照該頁面的 body class 來包覆該頁的樣式，避免污染其他頁面。

這是一個前台頁面可能的 Body class 範例: `stage-front module-front-article view-article-list layout-article-list h-no-transition env-env`

- View Body class 規則見: <https://windwalker.io/documentation/framework/core-concepts/views/views.md#body-classes>
- 所有頁面的 scss 並不會自動包覆 body class，請自行在該檔案內包覆。
  - MVC 內的 `assets/xxx.scss` 通常會有自動產生的 `.view-xxx` 包覆。
- Body class 不可當做 BEM block，否則將無法跨頁共用
  - MVC View 通常用 `.view-*` class 包覆
  - 靜態 page 或首次切版放至於 page 內時，用 `.view-page.layout-*` class 包覆

包覆方式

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

Bad/Good 範例

```scss
// Bad: 頁面 class 感染整頁，內部 BEM element 無法跨頁共用
.view-article {
  padding: 3rem; // <-- 不要加樣式在頂層包覆上
  &__header {} // <-- 不要把頂層包覆當成 BEM block
  &__title {}
}

// OK: 有包覆，但內部仍綁定頁面名稱，難以跨頁共用
.view-article {
  .article-page {
    padding: 3rem;
    .article-page-title {}
  }
}

// Good: 包覆 scope 獨立，內部區塊命名不綁頁面，可跨頁共用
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

## Class 命名與組織

### 樣式 variants 多時，可考慮形容詞在後

例如 `card-shadow`、`card-rounded`，而不是 `shadow-card`、`rounded-card`。

### 附加樣式控制，可考慮用 `h-*`

例如 `.card.h-shadow`、`.card.h-rounded`，而不是 `.card.card-shadow`、`.card.card-rounded`。

### 優先用 composition class names

例如 `.btn.btn-article-cta` 已繼承原本的 btn 。而不是 `.btn-article-cta` 再重寫樣式到上面

### 全域使用的 utilities 可以考慮繼承 BS 而不用自己來

例如 `.rounded-1|2|3|4|5` `.shadow-lg|xl|xxl` 而不用自己寫 `.h-shadow-xxl`，避免重複維護。

## 原始文件

(請使用 Atlassian MCP)

- <https://simular-outsourcing.atlassian.net/wiki/x/YQEN>
