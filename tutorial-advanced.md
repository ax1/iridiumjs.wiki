# TIPS & TRICKS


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


## Customize log layer

A default log layer is provided with the library. You can replace it by using your own layer. Just add `<div id="layer-log" style=""></div>` to your web page.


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

## Using ES6 modules

ES6 or ESM modules are implemented by major browsers. Since the modules dependencies are *statically* guessed when loading the module (and not in runtime), the ESM dependencies are loaded once (even if a dependency is requested many times). This is a nice feature for build tools because the build file contain only the features that will be requested (tree shaking), but it is not suitable in cases where the web app loads scripts (and pages with scripts) in runtime.

The `<script type="module">` can be used to encapsulate variables (as a replacement of IIFE functions). But if code is inserted in subpages, the export and import keywords would collide if the subpage is loaded multiple times. If using current build systems like Webpack, a file with all the dependencies is generated, and it could be loaded in the index page, so when a subpage is requested, the code is already available as a module. But to maximize the dynamic loading of pages provided by Iridium, you should either use traditional script tags (type is not "module") or wait for browsers to implement dynamic [import()](https://github.com/tc39/proposal-dynamic-import) feature.

## Dealing with object-like arrays
Problem: calling to array template retrieves the list of IDs, but calling each object later does not contain the ID, so it must be guessed from parent call. 

Recommendation: the items to retrieve from an array provider **should be always either of type "Array"** `[{ key1, val1, val2 }, { key2, val1, val2 },...]` **or Object with the identifier inside** (as RESTful resources does) `{ id_1:{ id, val1, val2 }, id_2:{ id, val1, val2 },...}` instead of partial Object `{ k1:{ val1, val2 }, k2:{ val1, val2 },...}`, **because the nested template will be much cleaner** compared on returning an object with objects inside but not having the key as property.

 The following examples shows how to implement the template in case no translation to array is possible:
- option 0: transform int array (just for demonstration purposes that it is much cleaner).
- option 1: use a section tag where one of the items is the key (this is needed because using an external scope would not work because the key is dynamic and the call to that scope is done inside another template).
- option 2: use a pipe function to detect the key based on the controller name.
- option 3: use plain Javascript to retrieve all the items and generate the nodes programmatically because this solution would be easier to understand than having a bloated template.

Option 0, using array:
```html
<div data-model="home-params" data-provider="params">
  <div data-model="home-params-item-{{0}}" data-provider="params/{{0}}">{{key}}: {{value}}</div>
</div>
```
Option 1: using an intermediate node in the skeleton
```html
<div data-model="home-params" data-provider="params">
  <div>
    <div style="display:hidden">{{0}}
    <div data-model="home-params-item-{{0}}" data-provider="params/{{0}}">{{getKey}}: {{value}}</div>
  </div>
<div>  
<script>
  ir.controller("home-params-item-{{0}}").extend({getKey(el) {..go to upper node and get key}})
</script>
```

Option 2: using the model name to extract the key:
```html
<div data-model="home-params" data-provider="params">
    <div data-model="home-params-item-{{0}}" data-provider="params/{{0}}">{{value|key}}: {{value}}</div>
  </div>
  <script>
    ir.controller("home-params-item-{{0}}").extend({key(el) { return this.name.replace('home-params-item-', '') }})
  </script>
```

