# PHP Code Style

# 前言

LYRASOFT 採用 [PER](https://www.php-fig.org/per/coding-style/) 標準作為主要開發風格。

另外，本文件後續將補充一些 PER 中沒有規範，但我們另行規範的風格，所有未列出或出現衝突的規範皆以 PER 為準。

本 md 文件只列出 PHP-CS-Fixer 沒有自動處理的項目。

### `return` 前空行

所有的 `return` 關鍵字上方必要空一行。

```php
$result = $db->loadObject();

return $result;
```

### 程式邏輯運作過程

編碼過程，建議每一行不同的邏輯控制皆空行，並且使用括號區隔的 Scope 空間上下也需要空行。

若連續變數賦值則不需空行。

範例：

```php
if ($avoid) {
    $filter = $this->getState('filter', []);
    $search = $this->getState('search');
    $data   = $this->getState('data', []);
    $table  = $this->getTable();

    $table->bind($data);

    $table->check();

    $table->store();
}
```

## 多行結尾逗號

多行陣列、函式參數與參數宣告允許保留結尾逗號：

```php
$array = [
    'foo',
    'bar',
];
```

# 判斷語法

## 強行別判斷

只要能確保型別不是變動的，我們皆以三等號 (`===` or `!==`) 來判斷，對效能有幫助，除非幫下判斷變數可能存在  
型別的變動(例如 `'1'` 與 `1`)，才使用 `==` 或 `!=`。

可以用 `$var === null` 取代 `is_null()`，效能較好。

確定是陣列時，可以用 `$var === []` 取代 `!count($var)` 或 `empty($var)` 來判斷空陣列 ，效能也較好。

其餘未列出的使用情境皆可用此規則來判斷。

### 簡單易懂

避免多重否定寫法混淆使用者：

```php
if (!$allowNull && !(($value !== null) && ($value !== ''))) {
}
```

## 換行

大多數的 function call, function 宣告等等，如果超過 120 個字元，建議換行，並且每一個參數都換行。

```php
$foo = $this->getFoo(
    $bar,
    $baz,
    $qux
);
public function getFoo(
    string $bar,
    string $baz,
    string $qux
): string {}
```

以下是 PER 允許的寫法與我們更偏好的寫法:

```php
// OK
foo($aLongParameter1, $aLongParameter2, [
    'a' => 1,
    'b' => 2,
], $aLongParameter3);

// Better
foo(
    $aLongParameter1, 
    $aLongParameter2, 
    [
        'a' => 1,
        'b' => 2,
    ],
    $aLongParameter3
);
```

## PHP-CS-Fixer

見 `./php-lint.md`

## 原始文件

(請使用 Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/h4BNbg>
