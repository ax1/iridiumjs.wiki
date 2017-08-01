# Lists or arrays

A list is defined the same way as with objects. The library already knows that the model is a list and repeat the template as many times as required.

```html
<li data-model='books' data-provider='["haskell.pdf","clojure.pdf","elixir.pdf"]'>
  <ul>{{0}}</ul>
</li>
```

When the model data is a list of items, we could perform some actions related only to lists. We could filter the content, sort the list, or even add a default item that is not in the model.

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

This is a common task when you are using `<select>` tags and you want to add a default value. Use the configure() customMethods parameter in the controller. With these methods you can do whatever to the model before or after the view is displayed.

```html
<select data-model='cars-filters1'>
  <option value='{{0.vendor}}'>{{0.vendor}}</option>
</select>
<script>
ir.controller('cars-filters1').configure([{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}], null, {
  customRead(){
    this.read().then(
      function(){
        ir.controller('cars-filters1').model._obj.unshift({"vendor":"none","model":""})
        ir.controller('cars-filters1').paint()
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
