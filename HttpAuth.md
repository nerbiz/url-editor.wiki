This class implements the [Stringable](https://github.com/nerbiz/url-editor/wiki/Stringable), [Arrayable](https://github.com/nerbiz/url-editor/wiki/Arrayable) and [Jsonable](https://github.com/nerbiz/url-editor/wiki/Jsonable) interfaces.

Example URL:
```php
$url = 'https://username:password@example.com';
$urlEditor = new UrlEditor($url);

// Get the HTTP Authentication credentials object
$httpAuth = $urlEditor->getHttpAuth();
```

Refer to the interfaces for all the ways to edit the HTTP Authentication credentials.
