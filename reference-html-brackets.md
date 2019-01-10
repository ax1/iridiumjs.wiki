# Variables inside html tags. Brackets {{}} notation

Bind data between the view (template) and the model.

Configure dynamically properties in the template.

Execute methods.

This notation can be inserted inside the html and in the tags properties as well. Resolution of the real javascript object is performed when the template is inited.

> Note: a different set of separators can be used, by setting them before initializing the library. Example: you can use `<%%>` `${}` ow whatever. See [tutorial-advanced.md]

### Syntax:

| nomenclature|         description   	|
|-----------------------------| --------------------------------------------------------------------------------------- |
|{{p1}}|                      if model is an object,the property of the model to work with   	|
|{{p1.p1...}}|                if model is an object with properties and subproperties   	|
|{{0}}|                       if model is an array, the item to work with
|{{0.p1}}|                    if model is an array of objects, the property to work with
|{{0.p1.3.k2...}}|            if model is a complex object, the property to work with
|{{operation()}}|             the method to be executed in the controller (ir.controller('test').operation = function(){})
|{{operation(this)}}|         the method with param `this` (`this` is assigned to the HTML element in the template )
|{{operation('hello')}}|      the method with a literal param  
|{{operation(this,'hello')}}| the method with several params (only this or literal params)
|{{(operation())}}.then(compare) or {{(operation())}};compare(lib)| execute method and chain to a normal javascript method with normal variables (this is the most powerful case because it allows to execute general code and access to whatever variables)
|"{{operation(key)}}"| SPECIAL CASE: if key is found in the model, calculates the real key and set the KEY it as parameter. This is a shorthand for {{operation('{{0}}.status')}} i.e: {{operation(0.status)}} would execute controller.operation('3.status'). Useful for for array indexes. Note: if the value is required instead of the key, using `pipes` is simpler.
|{{p1\|shrink\|capitalize}}|  pipes, execute some methods to display a modified p1 value
|{{p1}}whatever{{p2}}|        concatenate brackets
|{{otherModel:p1}}|           use data from a model different that the current one
|{{$queryString}}|            get the queryString itself (?33)
|{{$queryString:p1}}|         get data from queryString (?p1=33)
|{{$sessionStorage:p1}}|      get data from sessionStorage
|{{$localStorage:p1}}|        get data from locaStorage
|{{$p1}}|                     get data (copy) from window global variable (window.p1)
|<input value="{{p1}}"|       In forms, the property to bind with the model, and therefore, changes in that element will be automatically updated in the page


> Note: for HTML boolean properties (autofocus checked ....) the notation is the same.
 Simply put `checked="{{checked}}"` where {{checked}} (property or function) should be true or false.
 The output will be either `checked` or ``(void).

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
<!-- perform a custom method AFTER update in server is ok, or error -->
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
<!-- call a custom function -->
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
<!-- update message if too much coffee -->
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
<!-- add a boolean property -->
<form data-model="article-edit">
  <input name="title" autofocus="{{isNew()}}" value="{{title}}"/>
</form>
<script>
  ir.controller('article-edit').isNew=function(){
    if (this.model.get('title')) return true
    else return false
  }
</script>
```

```html
<!-- use a pipe function to prettify a variable -->
<div data-model="issue-25">
  <p>customer : {{customer}}</p>
  <p>time: {{timestamp|format}}</p>
</div>
<script>
  ir.controller('issue-25').format = function(value) {
    return (new Date(value)).toLocaleString()
  }
</script>
```

```html
<!-- execute a function with variables -->
<!-- only this and literals are allowed as params
  but you can get any other variable inside the function -->
<div data-model="issue-25">
  <p>customer : {{customer}}</p>
  <p>time: {{ format('toLocaleString', this) }}</p>
</div>
<script>
  ir.controller('issue-25').format = function(formatter, el) {
    const date = new Date(this.model.get('timestamp')) // note that `this` is the controller (as always)
    if(date.getDay() === 0) el.className = 'sunday' // the `el` is the <p> tag (the `this` in the html)
    return (new Date(value))[formatter]()
  }
</script>
```
