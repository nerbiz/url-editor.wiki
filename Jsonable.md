Classes implementing this interface can set their values using a JSON string, and can be converted to a JSON string.

```php
public function fromJson(string $json): self;

public function toJson(): string;
```

These classes implement this interface:  
Subdomains  
Tld  
Slugs  
Parameters

