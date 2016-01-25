# data-target

The container css selector to load html into. The destination of an *<a href>*. data-target="#id_name", data-target=".nav .summary" are valid values.

* Use **data-target** when you want to load the link contents into a container in the same page.

* Use **no property** when the container is figured out from the url link.

* Use **target** only when you want to open the link in a new tab (target is the standard html property). Otherwise use data-target or no property.

> If no container is found, the content will be loaded into <body>

### Examples:


```
#!html


<!--Load data into "cars" container (convention)-->
<a href="#/services/cars.html?offset=100">list of cars</a>
<!--idem, note that the container is taken from the url-->
<a href="#/services/cars?offset=100">list of cars</a>

<div id="cars"></div>
```

```
#!html


<!--Load data into "vehicles" container (configuration)-->
<a href="#/services/cars.html" data-target="#content .vehicles">list of cars</a>

<div id="content">
    <div class="vehicles"></div>
</div>
```


```
#!html


<!--Open the requested page in a new tab or window-->
<a href="#/services/cars.html" target="_blank">list of cars</a>
```
