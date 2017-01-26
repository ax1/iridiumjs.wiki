# Variables inside html tags. Brackets {{}} notation

Bind data between the view (template) and the model.

Configure dynamically properties in the template.

Execute methods.

This notation can be inserted inside the html and in the tags properties as well. Resolution of the real javascript object is performed when the template is inited.

### Syntax:

| nomenclature|         description   	|
|---|                   ---	|
|{{p1}}|                if model is an object,the property of the model to work with   	|
|{{function1()}}|       a function added to the controller (ir.controller('').function1=function(){})   	|
|{{p1.p1...}}|          if model is an object with properties and subproperties   	|
|{{0}}|                 if model is an array, the item to work with
|{{0.p1}}|              if model is an array of objects, the property to work with
|{{0.p1.3.k2...}}|      if model is a complex object, the property to work with
|{{operation()}}|       the method to be executed in the controller
|{{p1}}whatever{{p2}}|  concatenate brackets
|{{otherModel:p1}}|     use data from a model different that the current one
|{{$queryString}}|       get the queryString itself (?33)
|{{$queryString:p1}}|    get data from queryString (?p1=33)
|{{$sessionStorage:p1}}| get data from sessionStorage
|{{$localStorage:p1}}|   get data from locaStorage
|<input value="{{p1}}"| In forms, the property to bind with the model, and therefore, changes in that element will be automatically updated in the page

> Note: for HTML boolean properties (autofocus checked ....) the notation is the same. simply put `checked="{{checked}}"` where {{checked}} (property or funtion) should be true or false. The output will be either `checked` or ``(void).

### Examples:


 ```html


 <!-- items/cars returns a list of cars in json format -->
 <!-- GET items/cars='[{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}]' -->
 <div data-model="cars" data-provider="items/cars">
   <p> <a href="#/car-details/{{0.model}}" >{{0.vendor}} {{0.model}}</a></p>
 </div>

```


```html


<!-- items/cars/[model] returns one car, we could take the model from the querystring of the page  -->
<!-- change the name of the vendor and update data to server-->
<!-- GET items/cars/M3='{"vendor":"bmw","model":"M3"}' and page location="http://example/#/carDetails?M3"-->
<div data-model="car{{$queryString}}" data-provider="items/cars/{{$queryString}}">
  <p>vendor: {{vendor}}, model: {{model}}</p>
  <p>change vendor: <input value="{{vendor}}"></p>
  <p><button onclick="{{update()}}">save changes</button></p>
</div>
```

```html
<!--perform a custom method AFTER update in server is ok, or error  -->
<script>
 function smile(){ alert ("success!!");}
 function cry(){ alert ("error!!");}
</script>

<div data-model="car{{$queryString}}" data-provider="items/cars/{{$queryString}}">
  <p>vendor: {{vendor}}, model: {{model}}</p>
  <p>change vendor: <input value="{{vendor}}"></p>
  <p><button onclick="{{update()}}.then(smile,cry)">save changes</button></p>
</div>
```

```html
<!-- call a custom function-->
<div data-model="car21" data-provider="services/cars/21">
  <p>change name: <input name="carName" value="{{name}}"/></p>
  <p>
    <button onclick="{{general:delete()}}">delete</button>
  </p>
</div>
<script>
  ir.controller('general').check=function(){/*do whatever*/}
</script>
```

```html
<!-- update message if too much coffee-->
<div data-model="cups" data-provider="services/dailyCups">
  <p>daily cups of coffee: <input name="coffees" value="{{total}}"/></p>
  <p class="{{showCoffeeWarning()}}">Don't take so much coffee!!!</p>
</div>
<script>
  ir.controller('cups').showCoffeeWarning=function(){
    if (if this.model.get("total")>3) return ""
    else return "hidden"
  }
</script>
```

```html
<!-- add a boolean property-->
<form data-model="article-edit">
  <input name="title" autofocus="{{isNew()}}" value="{{title}}"/>
</div>
<script>
  ir.controller('article-edit').isNew=function(){
    if (this.model.get('title')) return true
    else return false
  }
</script>
```
