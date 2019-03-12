This trait adds some associative array operations for convenience.

```php
// Example URL
$url = 'https://example.com?foo=bar&test=1';
$urlEditor = new UrlEditor($url);
```

### Check whether an item exists

```php
$urlEditor->getParameters()->has('foo');
// true

$urlEditor->getParameters()->has('bar');
// false
```

### Get the value of an item

```php
$urlEditor->getParameters()->get('foo');
// 'bar'

$urlEditor->getParameters()->get('test');
// '1'

// The value is null, if the item doesn't exist
$urlEditor->getParameters()->get('bar');
// null

// But you can set a default value, which will be used instead of null
$urlEditor->getParameters()->get('bar', 'default');
// 'default'
```

### Add items

```php
$urlEditor->getParameters()->add('another', 'value');
// https://example.com?foo=bar&test=1&another=value

$urlEditor->getParameters()->mergeWith([
    'one' => null,
    'two' => 2,
]);
// https://example.com?foo=bar&test=1&another=value&one=&two=2
```

### Remove items

```php
$urlEditor->getParameters()
    ->remove('another')
    ->remove('one');
// https://example.com?foo=bar&test=1&two=2

$urlEditor->getParameters()->removeAt(1);
// https://example.com?foo=bar&two=2

$urlEditor->getParameters()->removeAt(10);
// No effect, because there aren't 11 items
```

### Classes that have this trait

[Parameters](https://github.com/nerbiz/url-editor/wiki/Parameters)