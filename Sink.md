## Sink
Sinks are partly inspired by how Laravel handles filesystems. Sinks can hold multiple pre-configured faucets (clients). You may have different configurations that you want to reuse throughout your code.

You can either pass in an existing instance, or pass in a closure and return a new instance from there.

#### Existing Instance
```php
$instance = (new Fetch(['base_uri' => 'https://httpbin.org']))
                      ->asUserAgent('CustomAgent/0.1')
                      ->accepts('application/x.kaede.v2+json');

Sink::registerFaucet('default', $instance);
```

#### Closure
```php
Sink::registerFaucet('image', function () {
    $config = [
        'base_uri' => 'https://custom-api-endpoint',
        'headers'  => [
            'User-Agent'    => 'CustomAgent/0.1',
            'Accept'        => 'application/x.kaede.v2+json',
            'Authorization' => 'Bearer ' . env('API_SECRET'),
        ],
    ];

    return new Fetch($config);
});
```

You can also just pass in a name, 