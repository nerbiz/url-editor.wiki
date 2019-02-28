You can provide a URL to the UrlEditor's constructor, and if you don't, the current URL will be used.

```php
use Nerbiz\UrlEditor\UrlEditor;

// Providing a URL
$url = 'https://example.com/page?foo=bar#lorem-ipsum';
$urlEditor = new UrlEditor($url);

// Using the current URL
$urlEditor = new UrlEditor();

// Or provide a URL after constructing
$urlEditor->setUrl($url);
```

With this you can get the URL parts, it is just a wrapper for PHP's [parse_url()](http://php.net/manual/en/function.parse-url.php) function:
```php
$urlEditor->getParts();

/*
Array
(
    [scheme] => https
    [host] => example.com
    [path] => /page
    [query] => foo=bar
    [fragment] => lorem-ipsum
)
*/
```

But that is a little mundane, there are more interesting things to do, like seeing if the URL is secure, or change that.

```php
$urlEditor->isSecure();
// true

$urlEditor->setIsSecure(false);
// http://example.com/page?foo=bar#lorem-ipsum
```
