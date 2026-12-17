# PHP 程式碼品質指引

## 基準規範

@./general-code-quality.md

## 集中宣告參數與 service

參數與 service 盡量在區塊上方宣告，避免塞在單行:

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

但如果多個區塊有自己的邏輯與任務，可以個別成一組 (Vue composition 也可以這樣寫):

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

## 每個功能，可以語意搜尋 Windwalker 標準作法

例如檔案寫入:

```php
// 當發現 filesystem 操作
mkdir(dirname($file));
file_put_contents($file, $content);

// 可以用 `filesystem` 搜尋 Windwalker 標準作法
\Windwalker\Filesystem\Filesystem::write($file, $content); // Auto create folders
```

例如 CURL or Http 呼叫:

```php
// 當發現 curl 操作
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
// ...

// 可以用 `http client` or `CURL` 搜尋 Windwalker 標準作法
$http = new \Windwalker\Http\HttpClient();
$res = $http->get($url);
```

### 減少深度巢狀函式呼叫

善用 Windwalker Collection / StringObject / piping / chaining 等工具，若環境在 8.5 or 8.6 以上，也可用 pipe + PFA。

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

## 設定參數優先採用物件風格

如果某個功能或套件的 options 同時提供陣列與物件兩種方式，請優先採用物件風格:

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

## 型別

### 參數型別經過轉換時，盡量更換變數乘載

用 if 也可以，不規定一定要三元運算子，以清楚易讀最重要

```php
    public function getAccountByBoard(Board|int $board): ?Account
    {
        $boardItem = is_int($board) 
            ? $this->orm->findOne(Board::class, ['id' => $board]) 
            : $board;
```
