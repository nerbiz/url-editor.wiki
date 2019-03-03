This class implements the [Stringable](https://github.com/nerbiz/url-editor/wiki/Stringable), [Arrayable](https://github.com/nerbiz/url-editor/wiki/Arrayable) and [Jsonable](https://github.com/nerbiz/url-editor/wiki/Jsonable) interfaces, and has the [HasArray](https://github.com/nerbiz/url-editor/wiki/HasArray) trait.

Example URL:
```php
$url = 'https://subdomain.example.com';
$urlEditor = new UrlEditor($url);

// Get the subdomains object
$subdomains = $urlEditor->getHost()->getSubdomains();
```

The subdomain values are set based on a [Host](https://github.com/nerbiz/url-editor/wiki/Host) object, which can also be set after constructing:
```php
$urlEditor->getHost()->getSubdomains()->fromHost(
    new Host('http://one.two.example.com')
);
// one.two
```

Refer to the interfaces and trait for all the ways to edit the subdomains.
