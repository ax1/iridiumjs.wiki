# TIPS & TRICKS

---

## Use your favourite name for the library

When the library is loaded, there are some javascript objects referencing to the same object, you can use any of them:

* iridium
* ir
* $ir

If you prefer to use your **own library name** , assign a new object to one of these library names, after the `<script src="iridium.js">` tag.

```html
<html>
    <head>
        <script src="iridium.js"></script>
        <script>var myApp=iridium;</script>
    </head>
</html>
```
---


## Use your favourite tag syntax for the library

If you are used to tag jsp <%=%>, php <?=?>, or whatever <^^>, you can also replace the {{}} syntax by your preferred syntax.

Just create `iridiumStartTag='<?'`; and `iridiumEndTag='?>'`; variables before loading the library.

```html
<script>
  var iridiumStartTag="<%=";
  var iridiumEndTag="%>";
</script>
<script src="iridium.js"></script>
```

---

## Customize log layer

A default log layer is provided with the library. You can replace it by using your own layer. Just add `<div id="layer-log" style=""></div>` to your web page.

---

## Dynamic URLs in controllers & routers

When a controller is configured, a server URL must be provided. This URL can be an static URL or it can be figured out only in real time. It is really easy to configure dynamic URLS, and there are several ways to achieve a dynamic url.


```javascript
//static: an static addr
ir.controller('my-data').configure('services/data/5801');

//dynamic: get the user id from model user-summary.id (this model was loaded before, so it was available)
ir.controller('my-data').configure('services/data/{{user-summary:id}}');

//dynamic: get the user from querystring in the page.
//for instance the url address is http://..../myapp/#/user-data?5801
//NOTE: use ir.getQueryString() instead of location.search, since the hashed '#' urls clean the location.search
var user=ir.getQueryString();
ir.controller('my-data').configure('services/data/'+user);
```

## Piping, prettify variables

This is really useful when the variable to be displayed must be post-processed, by keeping the variable inmutable. Check [pipes](reference-html-pipe)

```html
<!-- basic usage, format a date -->
<div data-model="mission" data-provider="mission/last">
  <p>{{timestamp|toDate}}</p>
</div>
<script>
  ir.controller("mission").toDate = function(value) { return new Date(value).toLocaleDateString() }
</script>
```
