# PHP Code Quality Guidelines

## General standards

@./general-code-quality.md

## Declare parameters and services centrally

Declare parameters and services near the top of a block; avoid compressing them into a single line:

```php
// Bad
$foo = $this->app->retrieve(FooService::class)->getFoo($io->getArgument('foo'));

// Good
$foo = $io->getArgument('foo');
$bar = $io->getArgument('bar');

$fooService = $this->app->retrieve(FooService::class);
$barService = $this->app->retrieve(BarService::class);

$foo = $fooService->getFoo($foo);
```

However, when multiple blocks have distinct logic and responsibilities, group them separately (this also works for Vue Composition API code):

```php
// Foo
$foo = $io->getArgument('foo');

$fooService = $this->app->retrieve(FooService::class);
$foo = $fooService->getFoo($foo);

// Bar
$bar = $io->getArgument('bar');

$barService = $this->app->retrieve(BarService::class);
$bar = $barService->getBar($bar);
```

## Find the Windwalker standard approach for each feature

For example, file writing:

```php
// When filesystem operations are detected
mkdir(dirname($file));
file_put_contents($file, $content);

// Search for the Windwalker standard approach using `filesystem`
\Windwalker\Filesystem\Filesystem::write($file, $content); // Auto create folders
```

For example, cURL or HTTP calls:

```php
// When cURL operations are detected
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
// ...

// Search for the Windwalker standard approach using `http client` or `cURL`
$http = new \Windwalker\Http\HttpClient();
$res = $http->get($url);
```

### Reduce deeply nested function calls

Make good use of Windwalker Collection, StringObject, piping, chaining, and similar tools. If the environment is PHP 8.5 or 8.6 or newer, pipe + PFA may also be used.

```php
// Bad
$activeNames = array_map(
    fn ($item) => $item->getName(),
    array_filter($items, fn ($item) => $item->isActive())
);

// Good
$activeNames = collect($items)
    ->filter(fn ($item) => $item->isActive())
    ->map(fn ($item) => $item->getName())
    ->dump();
```

## Prefer object style for configuration parameters

If a feature or package supports both array and object forms for options, prefer the object style:

```php
// Bad
new HttpClient([
    'headers' => [
        'Accept' => 'application/json',
    ],
]);

// Good
new HttpClient(
    new HttpClientOptions(
        headers: [
            'Accept' => 'application/json',
        ],
    )
);
```

## Types

### When converting a parameter type, prefer replacing the variable

Using an `if` statement is also acceptable; a ternary operator is not mandatory. Clarity and readability take priority.

```php
    public function getAccountByBoard(Board|int $board): ?Account
    {
        $boardItem = is_int($board)
            ? $this->orm->findOne(Board::class, ['id' => $board])
            : $board;
```
