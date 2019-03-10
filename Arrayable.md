Classes implementing this interface can set their values using an array, and can be converted to an array.

```php
public function fromArray(array $array): self;

public function toArray(): array;
```

These classes implement this interface:  
[HttpAuth](https://github.com/nerbiz/url-editor/wiki/HttpAuth)  
[Subdomains](https://github.com/nerbiz/url-editor/wiki/Subdomains)  
[Tld](https://github.com/nerbiz/url-editor/wiki/Tld)  
[Slugs](https://github.com/nerbiz/url-editor/wiki/Slugs)  
[Parameters](https://github.com/nerbiz/url-editor/wiki/Parameters)
