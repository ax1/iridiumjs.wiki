# Templates summary and examples


## Definition

A template is an HTML skeleton, that is rendered later into the browser by loading data dynamically. This process is not executed in the server, but in the client (the browser).

Check [data-model](reference-html-data-model), [data-provider](reference-html-data-provider) and [brackets {{}}](reference-html-data-brackets) notation for more info.

Examples (partial snippets for easy understanding):

## Static template

The data-model and data-provider are fixed and known when developing.

```html
<div data-model="car" data-provider="cars/murcielago">...</div>
```
If configuring the provider via javascript

```html
<div data-model="car">...</div>
<script>
  ir.controller("car").configure("cars/murcielago");
</script>
```

## Dynamic template

The data-model or data-provider depends on a variable

```html
<div data-model="car" data-provider="cars/{{queryString:id}}">...</div>
```
If configuring the provider via javascript

```html
<div data-model="car">...</div>
<script>
  ir.controller("car").configure("cars/"+ir.queryString("id"));
</script>
```

## Data provider (REST service or javascript object)

If data is retrieved from server (useful in production environments)

```html
<div data-model="car" data-provider="cars/murcielago">...</div>
```

```html
<div data-model="car">...</div>
<script>
  ir.controller("car").configure("cars/murcielago");
</script>
```

If data is retrieved from a custom object (useful for testing or when creating a service
 is just not needed)

```html
<div data-model="car" data-provider="{\"imageURL\":\"images/murcielago-highres.jpg\"}">...</div>
```

```html
<div data-model="car">...</div>
<script>
  object car={};
  car.imageURL="images/murcielago-highres.jpg";
  ir.controller("car").configure();
</script>
```

If data is retrieved as an object, from another model, but in String (JSON format).
This case is suitable when a resource is inside another resource (an not retrieved by calling any service)

```html
<div data-model="car" data-provider="{{parentModel:carData}}">...</div>
```

## Data from external variables

getting data from queryString, localStorage or sessionStorage

```html
<!--url is htpp://myWebsite/cars.html?id=37894524-->
<div data-model="car" data-provider="cars/{{queryString:id}}">
  <p>{{localStorage:lastItems}}</p>
</div>
```
```html
<div data-model="car">...</div>
<script>
  ir.controller("car").configure("cars/"+ir.queryString("id"));
</script>
```

getting data from other models already loaded (favouriteCars)
```html
<div data-model="car" data-provider="cars/{{queryString:id}}">
  <p>{{favouriteCars:lastItems}}</p>
</div>
```


## Nested templates

A template inside another template. Multiple nesting levels are allowed

```html
<div data-model="car" data-provider="cars/murcielago">
  <img src="{{imageURL}}"/>
  <p>{{description}}</p>
  <!--featuresID is taken from the parent "car" model-->
  <div data-model="features" data-provider="car-features/{{featuresID}}">
    <p>Engine {{engine}}</p>
    <p>Max speed {{speed}}</p>
  </div>
</div>
```
