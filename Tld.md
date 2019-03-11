This class implements the [Stringable](https://github.com/nerbiz/url-editor/wiki/Stringable), [Arrayable](https://github.com/nerbiz/url-editor/wiki/Arrayable) and [Jsonable](https://github.com/nerbiz/url-editor/wiki/Jsonable) interfaces, and has the [HasArray](https://github.com/nerbiz/url-editor/wiki/HasArray) trait.

Example URL:
```php
$url = 'https://one.two.example.co.uk';
$urlEditor = new UrlEditor($url);

// Get the TLD object
$tld = $urlEditor->getTld();

echo $tld->toString();
// co.uk
```

The list of valid TLDs used by this class is the [IANA TLD list](https://data.iana.org/TLD/tlds-alpha-by-domain.txt), but it is also possible to set your own list of valid TLDs:
```php
$urlEditor->getHost()->getTld()->setValidTldList([
    'com',
    'co',
    'uk', // .co.uk contains 2 separate TLDs
    ...
]);
```

Refer to the interfaces and trait for all the ways to edit the TLDs.
