```javascript
const ua = window.navigator.userAgent || "";

if (ua.indexOf("Trident") > 0 || ua.indexOf("Edge/") > 0) {
  const styleTags = document.querySelectorAll("svg style");
  Array.prototype.forEach.call(styleTags, function(styleTag) {
    styleTag.textContent += "";
  });
}
```