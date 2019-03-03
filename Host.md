This class implements the [Stringable](https://github.com/nerbiz/url-editor/wiki/Stringable) interface.

Example URL:
```php
$url = 'https://subdomain.example.co.uk/page?foo=bar&test=1#lorem-ipsum';
$urlEditor = new UrlEditor($url);
```

You can get the full hostname, or the hostname without subdomains and TLD:
```php
$urlEditor->getHost()->toString();
// subdomain.example.co.uk

$urlEditor->getHost()->getBasename();
// example
```

It's possible to change the basename of the host:
```php
$urlEditor->getHost()->setBasename('other-example');
// https://subdomain.other-example.co.uk/page?foo=bar&test=1#lorem-ipsum
```

To change the subdomains and/or TLD, have a look at [Subdomains](https://github.com/nerbiz/url-editor/wiki/Subdomains) and [Tld](https://github.com/nerbiz/url-editor/wiki/Tld).
