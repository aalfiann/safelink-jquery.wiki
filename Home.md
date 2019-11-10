Welcome to the `safelink-jquery` wiki!

## Table of contents
- [Getting Started](#getting-started)
- [API](#api)

### Getting Started
Here is the full example to using Safelink jQuery Plugin.
```html
<html>
<head></head>
<body>
<!-- Put position for first button -->
<div id="safelinker1"></div>
<p>Here is could be paragraph of your site.</p>
<!-- Put position for second button -->
<div id="safelinker2"></div>
<script src="https://cdn.jsdelivr.net/npm/rajaongkir-jquery@1.1.1/src/rajaongkir.min.js"></script>
<script>
  $(document).ready(function(){
    $('#safelinker1').Safelink({
      firstButtonText:'Click Here !!!',
      secondButtonText: 'Get Link !!!'
    }).build('#safelinker2');
  });
</script>
</body>
</html>
```
**Note:**
- Your URL must be having parameter safelink to make this plugin works.  
  example: `https://yourdomain.com?safelink=aHR0cHM6Ly9oZXhvZGVyLmNvbS9wb3N0L2NvbnRhY3Q=`
- Using `base64` cryptography standard.


### API