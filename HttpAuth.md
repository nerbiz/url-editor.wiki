This class implements the [Stringable](https://github.com/nerbiz/url-editor/wiki/Stringable), [Arrayable](https://github.com/nerbiz/url-editor/wiki/Arrayable) and [Jsonable](https://github.com/nerbiz/url-editor/wiki/Jsonable) interfaces.

```php
$urlEditor = new UrlEditor('https://example.com');

// Get the HTTP Authentication credentials object
$httpAuth = $urlEditor->getHttpAuth();
```

### Important note

Special characters need to be URL-encoded, or they will not work as expected.

```php
$httpAuth->fromArray([
    'username' => 'user',
    'password' => 'test/abc',
]);
// Wrong: https://user:test/abc@example.com

$httpAuth->fromArray([
    'username' => urlencode('user'),
    'password' => urlencode('test/abc'),
]);
// Right: https://user:test%2Fabc@example.com
```

### Setters

`urlencode()` is not used in these examples for brevity, but also because these values don't need encoding.

```php
// These setters all result in the same URL
$httpAuth->fromString('user:pass');
$httpAuth->fromArray(['user', 'pass']);
$httpAuth->fromArray([
    'username' => 'user',
    'password' => 'pass',
]);
$httpAuth->fromJson('["user", "pass"]');
$httpAuth->fromJson('{"username": "user", "password": "pass"}');
// https://user:pass@example.com
```

### Getters

```php
$httpAuth->toString();
// user:pass

$httpAuth->toArray();
/*
Array
(
    [username] => user
    [password] => pass
)
*/

$httpAuth->toJson();
// {"username":"user","password":"pass"}
```
