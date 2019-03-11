This class implements the [Stringable](https://github.com/nerbiz/url-editor/wiki/Stringable), [Arrayable](https://github.com/nerbiz/url-editor/wiki/Arrayable) and [Jsonable](https://github.com/nerbiz/url-editor/wiki/Jsonable) interfaces, and has the [HasArray](https://github.com/nerbiz/url-editor/wiki/HasArray) trait.

Example URL:
```php
$url = 'https://one.two.example.com';
$urlEditor = new UrlEditor($url);

// Get the subdomains object
$subdomains = $urlEditor->getSubdomains();

echo $subdomains->toString();
// one.two
```

Refer to the interfaces and trait for all the ways to edit the subdomains.
