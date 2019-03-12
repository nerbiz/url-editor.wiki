You can provide a URL to the UrlEditor's constructor, or use the current URL by providing 'current'.  
_The fragment (anchor) of the URL will not be set when using the current URL, because that is client-side._

```php
use Nerbiz\UrlEditor\UrlEditor;

// Providing a URL
$url = 'https://example.com/page/subpage?foo=bar&test=1#lorem-ipsum';
$urlEditor = new UrlEditor($url);

// Using the current URL
$urlEditor = new UrlEditor('current');

// Or provide a URL after constructing an empty object
$urlEditor = new UrlEditor();
$urlEditor->fromString($url);
```

You can do some basic things with the main object. To edit other parts of the URL, see the other Wiki pages.

#### See or change whether a URL is secure:

```php
$urlEditor = new UrlEditor('https://one.two.example.com');

$urlEditor->isSecure();
// true

$urlEditor->setIsSecure(false);
// http://one.two.example.com
```

#### Get or set the base of the domain name

```php
$urlEditor = new UrlEditor('https://one.two.example.com');

$urlEditor->getDomainBase();
// example

$urlEditor->setDomainBase('another-example');
// https://one.two.another-example.com
```

#### Check if a URL is valid

```php
// This can be any URL, regardless of what the object contains
$urlEditor->checkUrl('invalid-url');
// false
```

#### Get the base URL and full URL

```php
$url = 'https://example.com/page?foo=bar';
$urlEditor = new UrlEditor($url);

$urlEditor->getBase();
// https://example.com

$urlEditor->getFull();
// https://example.com/page?foo=bar
```

#### Redirect

You can redirect to the URL, optionally providing an HTTP status code.  
Of course you should be careful when using 301 redirects, unless you know what you're doing. The default status code is 302 for safety.

```php
$urlEditor = new UrlEditor('http://example.com');

// Some adjustments
$urlEditor->setIsSecure(true)
    ->setDomainBase('another-example');
$urlEditor->getSubdomains()->fromArray(['one', 'two']);
$urlEditor->getTld()->fromArray(['co', 'uk']);
$urlEditor->getSlugs()->fromArray(['page', 'subpage']);

// New URL:
// https://one.two.another-example.co.uk/page/subpage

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