---
applyTo: "**"
---

# PHP 程式碼審查指引

審查 PHP 程式碼變更、PR 或 diff 時，請遵守以下規則。

## 程式碼品質標準

@files/zh-TW/skills/lyrasoft-best-practice/references/cs/php-code-quality.md

## 各類最佳實踐

- ORM & DB 操作最佳實踐: `../../files/zh-TW/skills/lyrasoft-best-practice/references/windwalker/orm-best-practices.md`
- CRUD 與 Controller 開發最佳實踐: `../../files/zh-TW/skills/lyrasoft-best-practice/references/windwalker/crud-basic.md`

## Migrations 變更

一但偵測到 `resources/migrations/**` 下的現有檔案修改（非新建檔案），請發出提醒，確認網站 Schema 是否已 freeze，是否需要建立新 migration。

## PHP 型別反射性

檢查 PHP 程式碼是否遺失型別資訊。若 IDE 或靜態分析無法推斷型別，請建議修正。

### 複雜陣列、物件與 `json_decode` 結果

當資料為多欄位陣列、物件或解碼後的 JSON 時，建議補上 `@param`、`@return` 或 `@var` 的 shape。

```php
/**
 * @param array{
 *     id: int,
 *     name: string,
 *     tags?: list<string>,
 *     meta: array{created_at: string, source: 'api'|'web'}
 * } $payload
 */
function importPayload(array $payload): void { ... }

/**
 * @return array{id: int, name: string}|null
 */
function decodeUser(string $json): ?array { ... }
```

### 函式簽名中的 `mixed` 與 `array`

建議改用具體的型別宣告或 generics，取代 `mixed` 或單純的 `array`。

```php
/**
 * @template T of object
 * @param class-string<T> $class
 * @return T
 */
function make(string $class, mixed ...$args): object { ... }

/**
 * @param list<User> $users
 * @return array<int, string> User names keyed by ID
 */
function mapUserNames(array $users): array { ... }
```

### 跨變數傳遞的 Entity

當 Entity 經由陣列、`compact()`、序列化或無型別變數傳遞而遺失型別時，建議在類別層級加上 PHPDoc 宣告其結構。

```php
/** @var Keyword $item */
$item = $someDynamicActions();

/** @var ?Category $category */
$category = $orm->tryEntity($item->category);

/** @var Tag[] $tags */
$tags = array_maps($orm->toEntity(...), $item->tags); 
```

## 安全

任何安全問題皆應該盡量回報，以下只是一些常見的安全檢查項目，並非完整列表。

### 跳脫

- 可換行文字，不可使用 `{!! nl2br($text) !!}` 直接輸出換行文字，若要處理使用者任意輸入文字的換行，但又要能跳脫 HTML，Windwalker 內建 `html_escape($text)` ，可加上第二個參數 `html_escape($text, nl2br: true)`，會自動將換行轉成 `<br>`，並跳脫 HTML。
- JSON: 優先建議使用 `@json()` 跳脫 JSON 內容
- HTML Attributes: 優先建議使用 `@attr()` 跳脫 HTML attributes 內容避免 `{!! ... !!}`

### 輸入與驗證

- 檢查 IDOR (Controller / AJAX / API / View)
- 檢查是否權限穿透
- 檢查是否有路徑穿透
- 檢查是型別安全，或是意外的型別轉換 (例如字串變成 1)
- 檢查是否有 SQL Injection
- 檢查輸入或上傳內容是否可信任，是否限制檔案類型、大小、內容等。
- 檢查是否有 CSRF 防護

### 錯誤輸出

- Exception 內的錯誤訊息可以被 APP_VERBOSITY=0 or 1 關閉，所以只要確保不要輸出敏感資訊即可，像是資料庫連線資訊、密碼、金鑰等。
- ValidateFailException 的錯誤訊息無論如何都會被輸出，應該只包含 User 可讀的提示資訊
  - 另有 `VerbosityExceptionInterface` 介面可以記載詳細錯誤。
- 提醒使用者移除 `show()`、`dd()`、`dump()`、`var_dump()`、`print_r()`、`Query::debug()` 等除錯輸出。

### 避免濫用

- 如果有前台 download、聚合 download、發送聯繫表單、登入註冊 Email or newsletter 等高資源需求，建議開發者加上 Rate Limit，避免被濫用或攻擊。
- 分析任何寄送 Email 或通知訊息的程式，確保不會受到 Spam 發送或劫持。
- 避免可能的枚舉、猜測、偽造、暴力破解、重放攻擊、旁道攻擊等等可能性。

## 相關文件

- [Windwalker 4 官方文件 llms.txt](https://windwalker.io/llms.txt) - Windwalker 4 專案的官方文件索引，提供各種開發相關的文件連結。
  - [官方文件 REST API](https://docs.windwalker.io/search) - Windwalker 4 專案的官方文件搜尋工具，提供快速搜尋專案相關文件的功能。
  - [官方文件 MCP](https://docs-search.windwalker.io/mcp) - Windwalker 4 專案的官方文件 MCP (type=http) 伺服器，提供文件搜尋與查詢功能。
