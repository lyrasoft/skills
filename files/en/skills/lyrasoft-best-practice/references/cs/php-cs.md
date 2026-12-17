# PHP Code Style

# Introduction

LYRASOFT uses [PER](https://www.php-fig.org/per/coding-style/) as its primary coding standard.

This document supplements PER with additional conventions and lists only those that PHP-CS-Fixer does not handle automatically.

## Recommended style

- Always leave a blank line before the `return` keyword.
- Prefer strict comparisons with `===` or `!==` unless `==` or `!=` is necessary.
- Use `$var === []` to check for an empty array for better performance.
- Use `$var === null` instead of `is_null()` to check for null for better performance.
- Avoid confusing readers with multiple negations: `if (!$allowNull && !(($value !== null) && ($value !== '')))`

## Line wrapping

For most function calls, function declarations, and similar constructs, it is recommended to wrap lines longer than 120 characters and put each argument on its own line.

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

PER allows the following style, but we prefer the version below:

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

See `./php-lint.md`.

## Original sources

(Use Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/h4BNbg>
