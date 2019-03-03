This trait adds some array operations for convenience.

Example URL:
```php
$url = 'https://example.com/page/subpage?foo=bar&test=1#lorem-ipsum';
$urlEditor = new UrlEditor($url);
```

Check whether an item exists:
```php
$urlEditor->getSlugs()->has('subpage');
// true

$urlEditor->getSlugs()->has('foo');
// false
```

Add an item:
```php
// Append an item
$urlEditor->getSlugs()->add('another');
// https://example.com/page/subpage/another?foo=bar&test=1#lorem-ipsum

// Add an item at a particular index
$urlEditor->getSlugs()->addAt(2, 'between');
// https://example.com/page/subpage/between/another?foo=bar&test=1#lorem-ipsum
```

Classes that have this trait:  
[Subdomains](https://github.com/nerbiz/url-editor/wiki/Subdomains)  
[Tld](https://github.com/nerbiz/url-editor/wiki/Tld)  
[Slugs](https://github.com/nerbiz/url-editor/wiki/Slugs)