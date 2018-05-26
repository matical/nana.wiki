## Sink
Sinks can hold multiple pre-configured faucets (clients). You may have different configurations that you want to reuse throughout your code.

```php 
Sink::registerFaucet($name, array $config);
```

$config is passed directly to the underlying Guzzle instance, so refer to their [documentation](http://docs.guzzlephp.org/en/stable/request-options.html). 

Though you should keep in mind of things like
* `body`/`form_params`/`multipart`/`json`
* `sink`
* etc.

which should be avoided.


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

You can also just drop the 2nd parameter; a default instance will be registered (`new Fetch()`), though you'll be better off making requests with `Nana`.

## Usage
Sinks are partly inspired by how Laravel handles filesystems. To retrieve registered clients, use `Sink::faucet($name)`, it will return an instance of your registered client.

If a faucet is named *default* (see above), you can leave out `faucet()` and call client methods directly.

#### Examples
```php
Sink::get('/get'); // Use the "default" faucet to make a request.

Sink::faucet('image')->get('/get'); // Make a request to https://custom-api-endpoint/get
    
Sink::faucet('default')->get('/get'); // Same as the first example, but more explicit
```