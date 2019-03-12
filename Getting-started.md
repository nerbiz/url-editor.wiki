You can provide a URL to the UrlEditor's constructor, and if you don't, the current URL will be used.  
_The fragment (anchor) of the URL will not be set when using the current URL, because that is client-side._

```php
use Nerbiz\UrlEditor\UrlEditor;

// Providing a URL
$url = 'https://example.com/page/subpage?foo=bar&test=1#lorem-ipsum';
$urlEditor = new UrlEditor($url);

// Using the current URL
$urlEditor = new UrlEditor();

// Or provide a URL after constructing
$urlEditor->fromString($url);
```

You can check and change whether the URL is secure, as well as change the 'base' of the domain name.  
To edit other parts of the URL, see the other Wiki pages.

```php
$urlEditor = new UrlEditor('https://one.two.example.com');

$urlEditor->isSecure();
// true

$urlEditor->setIsSecure(false);
// http://one.two.example.com

$urlEditor->getDomainBase();
// example

$urlEditor->setDomainBase('another-example');
// http://one.two.another-example.com
```

You can get the base URL and full URL using the corresponding methods:

```php
$url = 'https://example.com/page?foo=bar';
$urlEditor = new UrlEditor($url);

$urlEditor->getBase();
// https://example.com

$urlEditor->getFull();
// https://example.com/page?foo=bar
```

When you're satisfied with how the URL looks, you can redirect to it, optionally providing an HTTP status code.  
Of course you should be careful when using 301 redirects, unless you know what you're doing. The default status code is 302 for safety.

```php
$urlEditor->redirect();
// Redirect with status code 302

$urlEditor->redirect(304);
// Redirect with a status code of your choosing
```

## Fluent interface

All the setter methods use a fluent interface, for instance:
```php
$url = 'https://example.com/';
$urlEditor = new UrlEditor($url);

$urlEditor->getSlugs()
    ->append('two')
    ->prepend('one');

$urlEditor->getFull();
// https://example.com/one/two
```