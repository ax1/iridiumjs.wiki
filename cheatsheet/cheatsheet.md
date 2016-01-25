[go to main page](../Home) | [go to reference](../reference/ir)


# CHEAT SHEET

## Use iridium ##


```
#!html

<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
<script src="iridium/iridium.js"></script>
<script>
    ir;//ir or iridium is the main object to work with
</script>
```



## Routing-navigation ##


```
#!html

<a href="#/details.html?id=33" >open item 33</a>
<div id=details></div>
```


## Template ##

### when model is an object with properties: ###


```
#!html

<div data-model="details-{{querystring.id}}" data-provider="services/details/{{querystring.id}}">
     <p>name: <span>{{name}}</span></p>
     <p>phone number: <span>{{phone}}</span></p>
     <p>edit phone number<input type="text" value="{{phone}}"/></p>
</div>
```


### when model is a list: ###


```
#!html

<div data-model="users" data-provider="services/users">
     <li>
        <ul>{{0}}</ul>
    </li>
</div>
```


### when model is a list of objects: ###


```
#!html

<div data-model="users" data-provider="services/users">
     <li>
        <ul>{{0.name}}</ul>
    </li>
</div>
```


## Controller ##

### configure from javascript  ###


```
#!html

<script>
    ir.controller("details").configure(url);
    ir.controller("details").configure(object);
    ir.controller("details").configure(url,{create:[funcOK,funcError], read...update...delete...});
</script>
```


### configure from html  ###

```
#!html


<div data-model="users" data-provider="services/users">
    <button onclick="{{update()}}">save</button>
    <button onclick="{{update()}}.then(functionOK,functionError)">save & notify</button>
</div>
```

[go to main page](../Home) | [go to reference](../reference/ir)
