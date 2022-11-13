# Lists or arrays

A list is defined the same way as with objects. The library already knows that the model is a list and repeat the template as many times as required.

```html
<li data-model='books' data-provider='["haskell.pdf","clojure.pdf","elixir.pdf"]'>
  <ul>{{0}}</ul>
</li>
```

When the model data is a list of items, we could perform some actions related only to lists. We could filter the content, sort the list, or even add a default item that is not in the model.

## Nested models in a list of complex objects

When the model is an array of complex objects, the template can be split into a set of templates, each having its own provider. The main advantage is that whenever the object is edited, only that resource is updated.

```html
<!--Web services GET /params and GET/PUT /params/$id -->
<div data-model="my-params" data-provider="params">
  <div data-model="my-params-{{0}}" data-provider="params/{{0}}">{{value}} at {{timestamp}}</div>
</div>
```
Nested models can also have custom methods. Declare them with the skeleton name. The functions will be attached later when creating the array elements.

```html
<div data-model="my-params" data-provider="params">
  <div data-model="my-params-{{0}}" data-provider="params/{{0}}">{{value|trim}} at {{timestamp}}</div>
</div>
<script>
  ir.controller('my-params-{{0}}').extend({ format:function(el) { return el.trim() })
</script>
```

The items to retrieve from an array provider **should be always of type "Array"** `[{ key1, val1, val2 }, { key2, val1, val2 },...]` instead of object `{ k1:{ val1, val2 }, k2:{ val1, val2 },...}`, because the nested template is much cleaner compared on returning an object with objects inside. The following example shows how to implement the template in case no translation to array is possible.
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

## Filter and sort data

just create a function appended to the controller. In the template, add the function name to the data-options tag. That function has the array as parameter and it should return the new array.

```html
<li data-model='books' data-options='filter|sort' data-provider='["haskell.pdf","clojure.pdf","elixir.word"]'>
  <ul>{{0}}</ul>
</li>
<script>
ir.controller('books').filter=function(arr){return arr.filter(el=>el.contains('.pdf'))}
ir.controller('books').sort=function(arr){return arr.sort()}
</script>
```

## Add a new element before displaying

This is a common task when you are using `<select>` tags and you want to add a default value.

Two ways
- use a pipe function in the data-options (simplest)
- override the controller.read() method (more flexible)

Add a pipe style function (the input is the array with the elements)
```html
<select data-model='cars-filters' onchange='{{cars:paint()}}' data-options="addDefault">
  <option value='{{0.vendor}}'>{{0.vendor}}</option>
</select>
<script>
  ir.controller('cars-filters').configure([{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}], null, {
    addDefault(arr) {return [{"vendor":"none","model":""}, ...arr]}
  })
</script>
```

Override the read() REST parameter in the controller. Note the `_read()` in the function.

```html
<select data-model='cars-filters1'>
  <option value='{{0.vendor}}'>{{0.vendor}}</option>
</select>
<script>
ir.controller('cars-filters1').configure([{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}], null, {
  read(){
    this._read().then(
      function(controller){
        controller.model._obj.unshift({"vendor":"none","model":""})
        controller.paint()
      }
    )
  }
})
</script>
```
## Retrieve the position of an item

When creating the elements, a [data-index](reference-html-data-index) attribute is generated automatically. Then, when a functions needs to know the item position, it invokes the model.indexOf(element) to get the position

```html
<!--mark first car -->
<div data-model="cars" data-provider='[{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}]'>
  <p>
    <a class="{{firstCar(this)}}" href="#/car-details/{{0.model}}">{{0.vendor}} {{0.model}}</a>
  </p>
</div>
<script>
  ir.controller('cars').firstCar = function(el) {
    if (this.model.indexOf(el) === 0) return 'best-car'
    else return ''
  }
</script>
```

## Retrieve the model key of an item

instead of getting the position of the item, the real key in the model can be also retrieved, so the function to be executed can be simpler. The syntax {{firstCar(0)}} is just a shorthand for {{firstCar({{0}})}}.

```html
<!--mark first car -->
<div data-model="cars" data-provider='[{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}]'>
  <p>
    <a class="{{firstCar(0)}}" href="#/car-details/{{0.model}}">{{0.vendor}} {{0.model}}</a>
  </p>
</div>
<script>
  ir.controller('cars').firstCar = function(key) {
    return key === '0' ? 'best-car' : ''
  }
</script>
```
