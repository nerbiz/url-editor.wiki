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

You can check if the URL is secure, or change that. To edit other parts of the URL, see the other Wiki pages.

```php
$urlEditor->isSecure();
// true

$urlEditor->setIsSecure(false);
// http://example.com/page?foo=bar#lorem-ipsum
```

You can get the base URL and full URL using the corresponding methods:

```php
$urlEditor->getBase();
// http://example.com

$urlEditor->getFull();
// http://example.com/page?foo=bar#lorem-ipsum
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
    ->append('one')
    ->append('two');

$urlEditor->getFull();
// https://example.com/one/two
```

## Composition

The UrlEditor class contains [Host](https://github.com/nerbiz/url-editor/wiki/Host), [Slugs](https://github.com/nerbiz/url-editor/wiki/Slugs), [Parameters](https://github.com/nerbiz/url-editor/wiki/Parameters) and [Fragment](https://github.com/nerbiz/url-editor/wiki/Fragment).

Getters:
```php
$host = $urlEditor->getHost();
$slugs = $urlEditor->getSlugs();
$parameters = $urlEditor->getParameters();
$fragment = $urlEditor->getFragment();

// Alias of getFragment()
$fragment = $urlEditor->getAnchor();
```
