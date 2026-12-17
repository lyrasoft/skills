# PHP Code Style

# 前言

LYRASOFT 採用 [PER](https://www.php-fig.org/per/coding-style/) 標準作為主要開發風格。

本文件補充一些 PER 中沒有，但我們另行規範的風格，只列出 PHP-CS-Fixer 沒有自動處理的項目。

## 建議風格

- 所有的 `return` 關鍵字上方必要空一行。
- 盡可能使用 `===` 或 `!==` 來判斷型別，除非有必要使用 `==` 或 `!=`。
- 空陣列可用 `$var === []` 來判斷，效能較好。
- NULL 判斷可用 `$var === null` 取代 `is_null()`，效能較好。
- 避免多重否定寫法混淆使用者: `if (!$allowNull && !(($value !== null) && ($value !== '')))`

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
