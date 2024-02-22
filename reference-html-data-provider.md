# data-provider

The **url of the service** (typically a REST service) to perform CRUD operations (create read update delete) . This is also the url to configure the controller.

This parameter is always related to [data-model](reference-html-data-model) and it must be set in the same tag as the data-model property.

This parameter is **optional**, since the controller can be configured by using javascript (no need for data-provider), or by using html (data-provider is mandatory).

Data-provider should be:

1. a relative url address, the result of a GET request to this address should be in json format. Absolute urls to external services are not allowed for security reasons.`services/cars/1177`
2. the localStorage and sessionStorage javascript variables (emulating a url service). Really useful for local preferences, local persistency, or for offline tasks.`localStorage/cars/1177` or `sessionStorage/cars/1177`
3. a JSON representation of an object (instead of calling an external url ,an object or array with the data can be provided).`'["milk","bread","jam"]'`
4. a global variable in the window scope. The quickest but also the dirtiest way to feed a template. Example: '$myVar', where window.myVar is an existing variable.

Data-model can be dynamically configured when loading the template by using {{}} notation.


Important: if you prefer to configure controller by using javascript instead of html, use the `ir.controller("name").configure(url)` method.

### Syntax:

`<tagName data-model="cars" **data-provider="items/cars"**...></tagname>` where tagName is any available html tag (div, section, p, etc...).

### Examples:

```html
<!-- Useful in development stages or when using other frameworks-->
<div data-model="user" data-provider="$user">
  <p>name: {{name}}</p>
</div>
<script>
  window.user = { name: 'Jason', height: 175 }
</script>
```

```html

<!-- items/cars returns a list of cars in json format -->
<!-- GET items/cars='[{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}]' -->
<div data-model="cars" data-provider="items/cars">
  <p>{{0.vendor}} {{0.model}}</p>
</div>


```


```html


<!-- items/cars/[model] returns one car, we could take the model from the querystring of the page  -->
<!-- GET items/cars/M3='{"vendor":"bmw","model":"M3"}' and page location="http://example/#/carDetails?M3"-->
<div data-model="car{{$queryString}}" data-provider="items/cars/{{$queryString}}">
  <p>{{vendor}} {{model}}</p>
</div>
```


```html
<!-- If we don't have developed the service yet, we can simulate by creating a file with json content  -->

<!-- file "http://example/tests/M3"-->
{"vendor":"bmw","model":"M3"}

<!-- file "http://example"-->
<div data-model="car-test" data-provider="tests/M3">
  <p>{{vendor}} {{model}}</p>
</div>
```

```html
<!-- Iterate from a list generated from the server when the page
 was requested (dynamic server page like php, asp, etc)
 For instance, get the available travel discounts for a user.
 That info is not available as a rest service, and therefore
 the server creates a custom page for that user.
 IMPORTANT: Note the double quotes in the items. Otherwise,
 the provider cannot be parsed into an object/array.
-->
<div data-model="discounts" data-provider='["10000 flight points","10 free local flights", "A weekend in Panama for free"]'>
  <p>{{0}} <button onclick="useDiscount">I want it</button></p>
</div>
```

```html
<!-- Create an empty object in localStorage (or read it if available) and use it as an external service -->
<div data-model="preferences" data-provider="localStorage/my-preferences">
  <p style='background-color:{{background}}'></p>
</div>
```
