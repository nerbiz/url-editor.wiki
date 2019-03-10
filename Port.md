This class implements the [Intable](https://github.com/nerbiz/url-editor/wiki/Intable) and [Stringable](https://github.com/nerbiz/url-editor/wiki/Stringable) interfaces.

Example URL:
```php
$url = 'https://example.com:8080';
$urlEditor = new UrlEditor($url);

// Get the port object
$port = $urlEditor->getPort();
```

Refer to the interfaces for all the ways to edit the port.
