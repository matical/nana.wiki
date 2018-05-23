This documentation is a WIP.

## Basic Example
```php
use ksmz\nana\Nana;

$response = Nana::get('https://httpbin.org/get');

$response->status(); // 200
$response->json()->url; // "https://httpbin.org/get"
$response->header('via'); // "1.1 vegur"

$response->body(); // <Raw JSON string>

$response->getHeaderLine('Date'); // All calls are proxied to the underlying PSR-7/Guzzle Response instance
```

## Configuring
There are 3 main ways to make a request. Choosing which method to use depends on **when** you wish to configure your clients.

Regardless of which method you're picking, all calls will **always** return a new instance of `Consume`.

### Consume
`Consume` is wrapper around Guzzle/PSR-7's Response. It provides a slightly terser syntax for many common tasks when interacting with APIs.

You can also access the underlying raw response instance by calling the methods directly. All calls made to automatically passed directly to `Response`. Checkout Guzzle's [documentation](http://docs.guzzlephp.org/en/stable/psr7.html) for the supported methods.

## Static Proxy
Every call made via Nana/static proxy will always return a new `Fetch` instance. 

# Examples

## with Static Proxy
```php
use ksmz\nana\Nana;

$json = Nana::withHeaders(['Authorization' => "Bearer $secret"])
            ->get('https://httpbin.org/get')
            ->json();
```

## new
```php
use ksmz\nana\Fetch;

$http = new Fetch(['base_uri' => 'https://httpbin.org']);
$json = $http->get('/get')
             ->json();


```

<details><summary>Output</summary><p>

```json
{#1757
  +"args": {#1753},
  +"headers": {#1767
    +"Accept": "application/json",
    +"Connection": "close",
    +"Host": "httpbin.org",
    +"User-Agent": "nana/0.1",
  },
  +"origin": "x.x.x.x",
  +"url": "https://httpbin.org/get",
}
```
</p></details>