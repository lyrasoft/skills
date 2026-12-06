# Unicorn JS Pipeline 與 PHP Adapter 運作方式

本文說明 Windwalker Unicorn 前端的 JS 載入流程，以及 PHP 端如何把資料與腳本交給前端。

## 整體流程

- PHP 端的 Script 物件（例如 `UnicornScript`、`BootstrapScript`、`FormScript`、`EditorScript`）負責宣告要載入的前端入口。
- FrontMiddleware|AdminMiddleware 會呼叫 `init()` 與 `main()`，把 Unicorn 初始化同時註冊 `@vite/` & `~/` 路徑。
- 官方文件
  - Windwalker Coee JS Development:  <https://windwalker.io/documentation/framework/frontend/javascript.md>
  - Unicorn JS: <https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md>

## 前端 App 與 Adapter

- Windwalker Core 本身的 App 會將所有 views 的路徑在 main.ts 展開，若要 debug 可追蹤 chunks。
- `useUnicorn()` 取得 `u` 物件，提供 event bus, macro, data, route, trans 等方法。
- 入口檔中呼叫 `useUnicornPhpAdapter()`，即可建立與 PHP 端的連接，這是透過 macro 做到的。（Unicorn macro 與 Blade macro 不同，不要混淆）
- `pushUnicornToGlobal()` 會把 `u` 暴露給 inline script 使用。
- 同一個套件不要同時使用 `import` 與 `useImport()`，否則會重複載入，新專案一律優先用 ES import。

## 資料傳遞

- `UnicornScript->data()` 可把資料傳給前端，JS 端用 `data()` 讀取。
- PHP 端的資料傳遞方法有：
  - `data(name, value)`：儲存任意值。同名時預設合併；第三個參數傳 `false` 會取代。
  - `translate('key')` 或 `translate('prefix.*')`：複製翻譯字串到 `unicorn.languages`，只複製頁面需要的 key。
  - `addRoute(name, path)`：註冊具名網址。
  - `exposeCspNonce()`：使用 CSP nonce 時呼叫，nonce 會以 `data('csp-nonce')` 讀取。
- JS 端讀取：
  - `data(name)`：讀取資料，例如 `data('user.tags')`；CSRF token 為 `data('csrf-token')`。
  - `trans(key)`：讀取翻譯字串。
  - `route(name, query)`：產生路由網址，名稱未註冊時會拋出錯誤。
  - `useSystemUri(part)`：取得 `full`、`path`、`root`、`current`、`route` 或 `script`。`useAssetUri()` 讀取資產路徑。
- JS 端以 `data(name, value)` 寫入的值只留在瀏覽器，不會回傳給 PHP。
- 這些資料都會以 JSON 出現在頁面原始碼中，任何能載入頁面的人都能讀取，因此不要放入密碼、API 金鑰或私人記錄。

範例（PHP）：

```php
$this->unicornScript->translate('user.edit.*');
$this->unicornScript->addRoute('user_delete', '/admin/user/delete');
$this->unicornScript->data('user.tags', $selectedTags);
```

範例（JS）：

```ts
import { data, route, trans } from '`windwalker-io/`unicorn-next';

const tags = data('user.tags');
const label = trans('user.edit.save');
const url = route('user_delete', { id: 5 }); // /admin/user/delete?id=5
```

## 主題與 UI Adapter

- Unicorn 的版面透過 `@theme` 別名解析，預設主題為 `views/ui/bootstrap5`。
- Bootstrap JS 透過 `useUITheme()` / `UIBootstrap5` 載入。
- 自訂 adapter 需要實作 `renderMessage()` 與 `clearMessages()`。

## 編輯器

- `useTinymce(selector)` 與 `useNuxtEditor(selector)` 會回傳控制器，提供 `getValue`、`setValue`、`insert`、`setEditable`。
- 同一個 selector 重複呼叫會得到同一個控制器。
- `TinymceEditorField` 繼承 `TextareaField`：
  - 工具列預設有 `full` 與 `simple` 兩種。
  - 可透過 `editorOptions()`、`uploadProfile()`、`imageUploadUrl()`、`stackName()`（預設 `uploading`）調整。
  - 伺服器端不會清理 HTML，需自行處理。
- `NuxtEditorField` 基於 TipTap / Nuxt UI `UEditor`：
  - 格式可為 `html`、`markdown`、`json`。
  - 透過 `NuxtFieldOptions` 與 `configureOptions()` 設定，建立時會觸發 `nuxt-editor:create`。
- 編輯器與許多元件都共用 `uploading` stack 來控制上傳過程的按鈕鎖定。

## 參考連結

- [Script 載入](https://windwalker.io/documentation/unicorn/services/script-loading.md)
- [Unicorn JS](https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md)
- [資料傳遞](https://windwalker.io/documentation/unicorn/javascript-frontend/basics/data-transfer.md)
- [Macro](https://windwalker.io/documentation/unicorn/javascript-frontend/basics/macros.md)
- [翻譯](https://windwalker.io/documentation/unicorn/javascript-frontend/utilities/translation.md)
- [主題設定](https://windwalker.io/documentation/unicorn/introduction/theming.md)
- [編輯器](https://windwalker.io/documentation/unicorn/javascript-frontend/ui/editors.md)
- [TinyMCE 編輯器欄位](https://windwalker.io/documentation/unicorn/form-fields/field-types/tinymce-editor.md)
- [Nuxt 編輯器欄位](https://windwalker.io/documentation/unicorn/form-fields/field-types/nuxt-editor.md)
