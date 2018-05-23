`Consume` supports macros (via [spatie/macroable](https://github.com/spatie/macroable)).

```php
Consume::macro('isTeapot', function () {
    return $this->status() === 418;
});

$response = Nana::get('https://httpbin.org/status/418');

$response->isTeapot(); // true
```

```php
Consume::macro('preloadHeaders', function () {
    return \GuzzleHttp\Psr7\parse_header($this->header('Link'));
});

$response = Nana::get('<h2 site with asset push>');

$response->preloadHeaders();
// => [                                                 
//      [                                               
//        0 => "<https://.../favicon.png>",    
//        "rel" => "preload",                           
//        "as" => "image",                              
//      ],                                              
//      [                                               
//        0 => "</css/app.css?id=...>",
//        "rel" => "preload",                           
//        "as" => "style",                              
//      ],                                              
//      [                                               
//        0 => "</js/app.js?id=...>",  
//        "rel" => "preload",                           
//        "as" => "script",                             
//      ],                                              
//    ]                                                 

```