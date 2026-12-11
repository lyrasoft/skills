---
applyTo: "**"
---

# PHP 程式碼審查指引

審查 PHP 程式碼變更、PR 或 diff 時，請遵守以下規則。

## 程式碼品質標準

@files/zh-TW/skills/lyrasoft-best-practice/references/cs/php-code-quality.md

## 各類最佳實踐

- ORM & DB 操作最佳實踐: `../../files/zh-TW/skills/lyrasoft-best-practice/references/windwalker/orm-best-practices.md`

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
function importPayload(array $payload): void
{
}

/**
 * @return array{id: int, name: string}|null
 */
function decodeUser(string $json): ?array
{
    /** @var array{id: int, name: string}|null $data */
    $data = json_decode($json, true);

    return $data;
}
```

### 函式簽名中的 `mixed` 與 `array`

建議改用具體的型別宣告或 generics，取代 `mixed` 或單純的 `array`。

```php
/**
 * @template T of object
 * @param class-string<T> $class
 * @return T
 */
function make(string $class, mixed ...$args): object
{
    return new $class(...$args);
}

/**
 * @param list<User> $users
 * @return array<int, string> User names keyed by ID
 */
function mapUserNames(array $users): array
{
    $result = [];

    foreach ($users as $user) {
        $result[$user->id] = $user->name;
    }

    return $result;
}
```

### 跨變數傳遞的 Entity

當 Entity 經由陣列、`compact()`、序列化或無型別變數傳遞而遺失型別時，建議在類別層級加上 PHPDoc 宣告其結構。

```php
/** @var Keyword $item */
$item = $someDynamicActions();

// OR
/** @var ?Category $category */
$category = $orm->tryEntity($item->category);

// OR

/** @var Tag[] $tags */
$tags = array_maps($orm->toEntity(...), $item->tags); 
```

## Download，登錄身分等，建議 Rate Limit

如果有前台 download、聚合 download、發送聯繫表單、登入註冊 Email or newsletter 等高資源需求，建議加上 Rate Limit，避免被濫用或攻擊。

## 相關文件

- [Windwalker 4 官方文件 llms.txt](https://windwalker.io/llms.txt) - Windwalker 4 專案的官方文件索引，提供各種開發相關的文件連結。
  - [官方文件 REST API](https://docs.windwalker.io/search) - Windwalker 4 專案的官方文件搜尋工具，提供快速搜尋專案相關文件的功能。
  - [官方文件 MCP](https://docs-search.windwalker.io/mcp) - Windwalker 4 專案的官方文件 MCP (type=http) 伺服器，提供文件搜尋與查詢功能。
