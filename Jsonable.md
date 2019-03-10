Classes implementing this interface can set their values using a JSON string, and can be converted to a JSON string.

```php
public function fromJson(string $json): self;

public function toJson(): string;
```

These classes implement this interface:  
[HttpAuth](https://github.com/nerbiz/url-editor/wiki/HttpAuth)  
[Subdomains](https://github.com/nerbiz/url-editor/wiki/Subdomains)  
[Tld](https://github.com/nerbiz/url-editor/wiki/Tld)  
[Slugs](https://github.com/nerbiz/url-editor/wiki/Slugs)  
[Parameters](https://github.com/nerbiz/url-editor/wiki/Parameters)