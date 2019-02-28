You can provide a URL to the UrlEditor's constructor, and if you don't, the current URL will be used.

```php
use Nerbiz\UrlEditor\UrlEditor;

// Providing a URL
$urlEditor = new UrlEditor('https://example.com/page?foo=bar#lorem-ipsum')

// Using the current URL
$urlEditor = new UrlEditor();
```