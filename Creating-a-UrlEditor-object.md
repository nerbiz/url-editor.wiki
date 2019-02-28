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

But that is a little mundane, there are more interesting things to do, like seeing if the URL is secure, or change that, or change the hostname of the URL.

```php
$urlEditor->isSecure();
// true

$urlEditor->setIsSecure(false);
// http://example.com/page?foo=bar#lorem-ipsum

$urlEditor->setHost('example.org');
// http://example.org/page?foo=bar#lorem-ipsum
```

To get the base URL or the full URL, use the following:

```php
$urlEditor->getBase();
// http://example.com

$urlEditor->getFull();
// http://example.com/page?foo=bar#lorem-ipsum
```

### To edit parts of the URL, see the other Wiki pages.

When you're satisfied with how the URL looks, you can redirect to it, optionally providing an HTTP status code.  
Of course you should be careful when using 301 redirects, unless you know what you're doing. The default status code is 302 for safety.

```php
$urlEditor->redirect();
// Redirect with status code 302

$urlEditor->redirect(304);
// Redirect with a status code of your choosing
```
