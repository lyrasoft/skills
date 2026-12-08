# PHP Lint (PHP-CS-Fixer)

## 前言

若是 Windwalker 專案，通常使用 `php-cs-fixer` 進行程式碼檢查與修正。

一般來說專案會預裝 `friendsofphp/php-cs-fixer`，並在根目錄有 `.php-cs-fixer.dist.php` 設定檔案。Composer 也會遇先準備好指令：

```json
"cs-check": "bash bin/php-cs-fixer check --diff",
"cs-fix": "bash bin/php-cs-fixer fix",
```

如果沒有這兩個指令，可以嘗試用 `vendor/bin/php-cs-fixer` 來執行。

LYRASOFT 使用 PER Code Style，詳細請見 `./php-cs.md`

## 執行方式

```bash
# 檢查程式碼
composer cs-check

# OR
php ./vendor/bin/php-cs-fixer check --diff

# -------

# 修正程式碼
composer cs-fix

# OR
php ./vendor/bin/php-cs-fixer fix
```

指定特定檔案:

```bash
composer cs-check -- --path-mode=intersection packages/cache/src/CachePool.php
composer cs-fix -- --path-mode=intersection packages/cache/src/CachePool.php
```

`--path-mode=intersection` 會保留 Finder 的排除設定。修正後請再執行一次檢查並檢視 diff。直接執行 `composer cs-check` / `composer cs-fix` 會掃描整個設定範圍，僅在確定需要時使用。

## 設定檔

我們的 PHP-CS-Fixer 設定檔可能會長這樣，這補充了一些 PER 不足的部分:

```php
return [
    '@PER-CS' => true,

    // Project conventions on top of PER Coding Style
    'declare_strict_types' => true,
    'new_expression_parentheses' => true,
    'new_with_parentheses' => [
        'anonymous_class' => true,
        'named_class' => true,
    ],
    'nullable_type_declaration_for_default_null_value' => true,
    'no_unused_imports' => true,
    'single_quote' => true,
    'trailing_comma_in_multiline' => false,
    'method_argument_space' => [
        'on_multiline' => 'ensure_fully_multiline',
    ],
    'concat_space' => [
        'spacing' => 'one',
    ],
    'array_syntax' => [
        'syntax' => 'short',
    ],
    'phpdoc_align' => [
        'align' => 'vertical',
        'spacing' => 2,
    ],
    'phpdoc_summary' => false,
    'phpdoc_to_comment' => false,
    'yoda_style' => false,
    'increment_style' => false,
    'global_namespace_import' => [
        'import_classes' => null,
        'import_constants' => null,
        'import_functions' => null,
    ],
];
```
