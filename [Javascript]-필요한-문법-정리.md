## 현재 URL, 경로 가져오는 방법
```javascript
var pathname = window.location.pathname; // Returns path only (/path/example.html)
var url      = window.location.href;     // Returns full URL (https://example.com/path/example.html)
var origin   = window.location.origin;   // Returns base URL (https://example.com)
```
### Ref
https://88240.tistory.com/385