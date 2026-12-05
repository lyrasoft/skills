# 設計稿轉程式（切版）工作說明

## 適用範圍

- 這邊以 PHP / Windwalker / Bootstrap / Blade 切版為例
- 若是本地單頁 Vue + Bootstrap 相關切版也包含。
- Nuxt / Vue SPA 等完整 Vue 應用則不包含在內。

## 參考文件

- 正確使用 Bootstrap SCSS & Utilities Classes: `./bootstrap-scss.md`
- CSS / SCSS 組織規範指引: `./../organizing/css-scss-organizing.md`

## 基本結構

如果專案是 Windwalker 專案

- Blade 模版檔案
  - 主要共享模版檔案放置在 `/views` 目錄下，包含頁面框架、元件等。
    - 前台版面放在 `/views/global` 下面，包含 body / header / footer / layout 等。
  - 各 MVC 頁面檔案放在 `/src/Module/{Stage}/{Subject}/views` 目錄下，但初期切版 MVC 未建立時不放這裡。
  - 靜態頁面放在 `/views/front/page/{aaa/bbb}` 下，對應網址會是 `page/{aaa/bbb}` 。
    - `/views/front/page/theme/` 是受到保護的目錄，要啟用 `dev.php/` 才看的到，通常用於 MVC 尚未建立時的初期切版檔案放置。
  - Home 本身一開始就有 Home MVC，所以初次切版就直接放 MVC 內即可。
  - 若使用者指示初期切版，但偵測到有對應 MVC 已存在，請詢問使用者放置位置。
- CSS / SCSS 檔案
  - 主要共享 CSS / SCSS 檔案放置在 `/resources/assets/scss` 目錄下，包含元件樣式、版面樣式等。
  - 各 MVC 頁面 CSS / SCSS 檔案放在 `/src/Module/{Stage}/{Subject}/assets/` 目錄下。
  - 靜態頁面沒有自己的 assets 目錄，可以考慮先用 Blade macro 或放在 `/assets/scss/front/page/` 下。
- Images 檔案
  - Images 檔案放置在 `/resources/assets/images` 目錄下，包含元件圖片、版面圖片等。
  - 依照頁面或 MVC 結構切分子目錄
    - 前台頁面 `/resources/assets/images/front/{aaa/bbb}/` 下。
    - 後台頁面 `/resources/assets/images/admin/{aaa/bbb}/` 下。
    - 共用圖片如 icons / logos: `/resources/assets/images/global/` 下。
  - 引入 Images 時請使用 `$asset->path('~/images/...')` 取得正確路徑，見 `../../../windwalker/references/knowledge/frontend-and-assets.md`

## 工作流程

- 使用者會指定一個頁面的 Figma 設計稿，並提供給你切版。
- 可以從專案現有的 `design-system` 頁面取得可用元件資訊，以及 SCSS 檔案中取用共用樣式。
- 你需要依照設計稿，將頁面切成 Blade 模版檔案，放置在正確位置，並將樣式寫在 SCSS 檔案中。
- 將圖片抽取出來放置到合適的位置，依照其功能正確命名，不要使用亂數編碼。

## 任務變體

### header / footer 等

- Header / Footer 的 wrapper class 可以用 `l-main-header` / `l-main-footer`
- 若有 hover dropdown 選單需求，或 Mobile offcanvas 選單需求，請直接看 [Luna 選單功能快速手冊](https://lyrasoft.atlassian.net/wiki/spaces/Windwalker/pages/1632075786/Luna)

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

## 注意事項

### CSS/JS

- 如果有需要全域 js 代碼，請不要寫在 `main.ts` 內，應該要放置到 `resources/assets/src/{front|admin}` 內，並依照需求 import
- MVC page 本身的 ts 代碼可以放在該 page 的 assets 目錄下。
- Static page 的 ts 代碼，較短可以考慮放在 Blade macro 內，較長或有重用需求，可以放在 `resources/assets/src/{front|admin}`。
- 需引入第三方套件的話，可以在該頁面直接用正常 ES import，Vite 會處理編譯問題。並可根據需要補上 `resources/assets/src/types`。 `
- CSS Class 樣式命名與組織，見 [CSS / SCSS Best Practices：Class 命名與組織](../organizing/css-scss-organizing.md#class-命名與組織)

### Design System 合規

- 如果 Design System 有提供專屬元件，可優先採用，並依照頁面需求延伸樣式。
- 非必要不要把 Design System 元件改掉，或全域覆蓋，有疑問時可以詢問使用者。
- 如果發現明顯是 Design System 的錯誤，請回報給使用者，並等待使用者確認後再進行修改或發送新 Issue。
- Design System 未覆蓋的樣式或元件，先獨立包在頁面 scope 內編寫，但可詢問使用者是否要加入到 Design System 內建立專屬元件。

## 驗證

- 結束後，請使用 e2e 測試檢查頁面是否有壞掉的版面或不符合設計稿之處。
- 如果本次工作範疇包含 RWD 或手機版，請同時檢查各版面寬度顯示狀態。
- 確認樣式正確符合 Design System 規範，並且沒有覆蓋到原有的元件樣式，也正確重用或延伸 Design System 提供的專用元件。

## 參考文件

- Blade Macro: <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
- Windwalker JS Flow: <https://windwalker.io/documentation/framework/frontend/javascript.md>
- Unicorn JS Flow: <https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md>
