Classes implementing this interface can set their values using a string, and can be converted to a string.

```php
public function fromString(string $string): self;

public function toString(): string;

public function __toString(): string;
```

These classes implement this interface:  
[UrlEditor](https://github.com/nerbiz/url-editor/wiki/Getting-started)  
[HttpAuth](https://github.com/nerbiz/url-editor/wiki/HttpAuth)  
[Host](https://github.com/nerbiz/url-editor/wiki/Host)  
[Port](https://github.com/nerbiz/url-editor/wiki/Port)  
[Subdomains](https://github.com/nerbiz/url-editor/wiki/Subdomains)  
[Tld](https://github.com/nerbiz/url-editor/wiki/Tld)  
[Slugs](https://github.com/nerbiz/url-editor/wiki/Slugs)  
[Parameters](https://github.com/nerbiz/url-editor/wiki/Parameters)  
[Fragment](https://github.com/nerbiz/url-editor/wiki/Fragment)
