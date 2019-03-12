This trait adds some array operations for convenience.

```php
// Example URL
$url = 'https://example.com/page/subpage';
$urlEditor = new UrlEditor($url);
```

### Check whether an item exists

```php
$urlEditor->getSlugs()->has('subpage');
// true

$urlEditor->getSlugs()->has('foo');
// false
```

### Add items

```php
// Append an item
$urlEditor->getSlugs()->append('another');
// https://example.com/page/subpage/another

// Prepend an item
$urlEditor->getSlugs()->prepend('first');
// https://example.com/first/page/subpage/another

// Add an item at a particular index
$urlEditor->getSlugs()->addAt(2, 'between');
// https://example.com/first/page/between/subpage/another
```

### Remove items

```php
// Append the same slugs for the remove example
$urlEditor->getSlugs()->append('another');
$urlEditor->getSlugs()->append('another');
// https://example.com/first/page/between/subpage/another/another/another

// Remove the first occurrence
$urlEditor->getSlugs()->remove('another');
// https://example.com/first/page/between/subpage/another/another

// Remove all occurrences
$urlEditor->getSlugs()->remove('another', true);
// https://example.com/first/page/between/subpage

// Remove an item at a particular index
$urlEditor->getSlugs()->removeAt(2);
// https://example.com/first/page/subpage
```

### Classes that have this trait

[Subdomains](https://github.com/nerbiz/url-editor/wiki/Subdomains)  
[Tld](https://github.com/nerbiz/url-editor/wiki/Tld)  
[Slugs](https://github.com/nerbiz/url-editor/wiki/Slugs)