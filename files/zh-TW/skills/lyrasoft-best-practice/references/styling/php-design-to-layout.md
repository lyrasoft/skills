# 設計稿轉程式（切版）工作說明

## 適用範圍

- 這邊以 PHP / Windwalker / Bootstrap / Blade 切版為例
- 若是本地單頁 Vue + Bootstrap 相關切版也包含。
- Nuxt / Vue SPA 等完整 Vue 應用則不包含在內。

## 參考文件

- 正確使用 Bootstrap SCSS & Utilities Classes: `./bootstrap-scss.md`
- CSS / SCSS 組織規範指引: `./../organizing/css-scss-organizing.md`

## 基本檔案結構

@../assets/assets-files-structures.md

## 工作流程

- 使用者會指定一個頁面的 Figma 設計稿，並提供給你切版。
- 可以從專案現有的 `design-system` 頁面取得可用元件資訊，以及 SCSS 檔案中取用共用樣式。
- 你需要依照設計稿，將頁面切成 Blade 模版檔案，放置在正確位置，並將樣式寫在 SCSS 檔案中。
- 將圖片抽取出來放置到合適的位置，依照其功能正確命名，不要使用亂數編碼。

## 任務變體

### header / footer 等

- Header / Footer 的 wrapper class 可以用 `l-main-header` / `l-main-footer`
- Header 選單優先使用 `<x-menu-root :menu="$menu" class="navbar-nav" dropdown tag="ul"></x-menu-root>` 以顯示 hover 下拉選單 
  - 詳細選單文件，或者若有 Mobile offcanvas 選單需求，請直接看 [Luna 選單功能快速手冊](https://lyrasoft.atlassian.net/wiki/spaces/Windwalker/pages/1632075786/Luna)
- 如果 Header 設計為 sticky，請額外在 `html` 加上 `scroll-padding-top` 讓頁面滾動統一位移避免蓋住目標。

### Banner / Hero 等

- 我們通常用 Swiper 處理 Banner 輪播，但使用者若沒下指令，請先不要加上 Swiper 功能，先切成靜態版面。
- Banner / Hero 的 wrapper class 可以用 `l-banner` / `l-hero`，並依照設計稿需求加上 `l-banner--{name}` / `l-hero--{name}` 來區分不同風格或頁面需求。
- 內部再用 `__title` / `__content` / `__image` 等 BEM 命名，方便後續維護。

### Landing Page / Home Page

- 任何屬於 features 展示類的形象頁面，通常會有多個區塊
- 優先用 `<section>` 包覆每個區塊，並用 `l-section.l-section--{name}` 命名，方便後續維護，若不同頁面的 section 風格不同，可以自己更改 section 命名。
- section 內的標題可以用 `<header>` 包住標題元素
- section 內的內容可以用 `<div class="l-section__content">` 包住，方便後續維護

### 內容列表頁

- Article / News / Blog / FAQ / Product 等內容列表頁面，通常會有多個項目
- 可用 `<article>` 包覆每個內容項目，並用 `<aside>` 標註資訊或周邊區塊，優化 SEO 與可讀性
- 整個列表可以用 `<section>` 包覆
- 可根據性質直接加入 microdata / schema.org 標註

### 內容內頁

- Article / News / Blog / FAQ / About 等內容頁面，通常會有單一區塊
- 優先用 `<article>` 包覆內容，並用 `<aside>` 標註資訊或周邊區塊，優化 SEO 與可讀性
- 可根據性質直接加入 microdata / schema.org 標註

### 任何頁面都適用

- 如果目標是靜態 page 頁面應該要有位置與名稱等資訊，例如 `article/article-list` ，若名稱不清楚或無法從設計稿做判斷，請使用者提供。
- 根據文件將檔案放在正確的位置，依照 header or 指定的選單註冊檔案結構加上選單連結。
  - 頂部導航選單通常位在: `resources/menu/front/mainmenu.menu.php`
  - 選單編寫文件請見: <https://windwalker.io/documentation/luna/systems/menu/static-menus.html#loading-from-files> 

## 注意事項

### CSS/JS

- 位置與引入方式見 `../assets/css-js-imports.md`
- 所有動態都不需要考量 `prefers-reduced-motion` 設定，除非使用者明確說要處理

### 圖片處理

@../assets/image-handling.md

### Design System 合規

- 如果 Design System 有提供專屬元件，可優先採用，並依照頁面需求延伸樣式。
- 非必要不要把 Design System 元件改掉，或全域覆蓋，有疑問時可以詢問使用者。
- 如果發現明顯是 Design System 的錯誤，請回報給使用者，並等待使用者確認後再進行修改或發送新 Issue。
- Design System 未覆蓋的樣式或元件，先獨立包在頁面 scope 內編寫，但可詢問使用者是否要加入到 Design System 內建立專屬元件。

### 版面與元件

- 明顯為連結用的樣式，如 News、Articles 列表，預先將 `<a href="#">` 做上去，不要只有 `<div>` or `<li>` 以免真的套用連結時樣式跑掉。
  - 若擔心遭到 Code Review 回報，加上註解表示未來將加入正式連結

### JS/TS 編寫

- TypeScript in MVC Best Practice: `../windwalker/mvc-ts-best-practices.md`

### 視覺特效與動態功能

@web-effect.md

### 假資料

- 預期某些版面應該是動態資料時，可先用變數裝載假資料，並註解 `// Todo:` 提醒取代

```blade
<?php
// Todo: 這裡應該要從資料庫 xxx 抓取產品資料
$products = [
    // ...
];
?>
@foreach ($products as $product)
    <div class="c-product">
        <h3 class="c-product__title">{{ $product['title'] }}</h3>
        <p class="c-product__description">{{ $product['description'] }}</p>
    </div>
@endforeach
```

## 驗證

- 結束後，請使用 e2e 測試檢查頁面是否有壞掉的版面或不符合設計稿之處。
- 如果本次工作範疇包含 RWD 或手機版，請同時檢查各版面寬度顯示狀態。
- 確認樣式正確符合 Design System 規範，並且沒有覆蓋到原有的元件樣式，也正確重用或延伸 Design System 提供的專用元件。

## 參考文件

- Blade Macro: <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
- Windwalker JS Flow: <https://windwalker.io/documentation/framework/frontend/javascript.md>
- Unicorn JS Flow: <https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md>
