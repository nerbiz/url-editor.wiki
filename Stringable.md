Classes implementing this interface can set their values using a string, and can be converted to a string.

```php
public function fromString(string $string): self;

public function toString(): string;

public function __toString(): string;
```

These classes implement this interface:  
[UrlEditor](https://github.com/nerbiz/url-editor/wiki/Getting-started)  
Host  
Subdomains  
Tld  
Slugs  
Parameters  
Fragment
