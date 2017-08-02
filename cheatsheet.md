# CHEAT SHEET

## Use iridium ##

```html
<script src="iridium/iridium.js"></script>
<script>
    ir // ir or iridium is the main object to work with
</script>
```


## Routing-navigation ##

```html

<a href="#/details.html?id=33" >open item 33</a>
<div id="details"></div>
```


## Template ##

### when model is an object with properties:


```html
<div data-model="details-{{$querystring.id}}" data-provider="services/details/{{$querystring.id}}">
     <p>name: <span>{{name}}</span></p>
     <p>phone number: <span>{{phone}}</span></p>
     <p>edit phone number<input type="text" value="{{phone}}"/></p>
</div>
```


### when model is a list:


```html
<div data-model="users" data-provider="services/users">
     <li>
        <ul>{{0}}</ul>
    </li>
</div>
```


### when model is a list of objects:


```html

<div data-model="users" data-provider="services/users">
     <li>
        <ul>{{0.name}}</ul>
    </li>
</div>
```


## Controller ##

### configure from javascript


```html

<script>
    ir.controller("details1").configure(url)
    ir.controller("details2").configure(object)
    // if ad-hoc methods ar needed
    //
    //
    ir.controller("details3")extend({
      reset() { this.model.set(data, {}) },
      prettyfy(name) { return `dear ${name}` }
    }).configure(url)
</script>
```


### configure from html

```html

<div data-model="users" data-provider="services/users">
    <button onclick="{{update()}}">save</button>
    <button onclick="{{update()}}.then(functionOK,functionError)">save & notify</button>
</div>
```
