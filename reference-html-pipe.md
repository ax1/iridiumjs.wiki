# Pipes (post-processing content)

Get some data as input and produce new data as output

A pipe works the same as Linux pipes. When executing a command, the result of the command can be passed as input to another command to process it and return new content to a new pipe or to the end of the process.

> This feature can be useful **to format data** or **filter content**, by keeping the original data unaltered.

Pipes can be chained, so you can, for instance, first filter data and then format it.

> You can use pipes, or forget them, since the same functionality can be achieved by using custom functions  `({{execSomething()}})`. As a general rule, use pipes for simple formatting of data and custom functions for complex behaviour.  

When using arrays, the pipe operator `|` acts a modifier(filter, add, ...) of the elements of the array, see [tutorial-lists]

### Syntax:

{{variable | pipe}}
{{variable | pipe_1 | pipe_2 | ... }}

The pipe is just a normal function linked to the controller, taking the result of the left part as input and returning the processed content. The function can also perform other operations like showing pop-ups, updating other element, and so on. The only requirement is that the function must return some content (String, number, etc).

### Examples:

```html
<!-- basic usage, format a date -->
<div data-model="mission" data-provider="mission/last">
  <p>{{timestamp|toDate}}</p>
</div>
<script>
  ir.controller("mission").toDate = function(value) { return new Date(value).toLocaleDateString() }
</script>
```

```html
<!-- update message if too much coffee (GENERAL USE) -->
<div data-model="cups" data-provider="services/dailyCups">
  <p>daily cups of coffee: <input name="coffees" value="{{total}}"/></p>
  <p class="{{showCoffeeWarning()}}">Don't take so much coffee!!!</p>
</div>
<script>
  ir.controller('cups').showCoffeeWarning = function() {
    if (this.model.get("total") > 3) return ""
    else return "hidden"
  }
</script>

<!-- Another way, update by using pipes -->
<div data-model="cups" data-provider="services/dailyCups">
  <p>daily cups of coffee: <input name="coffees" value="{{total}}"/></p>
  <p class="{{total|showCoffeeWarning}}">Don't take so much coffee!!!</p>
</div>
<script>
  ir.controller('cups').showCoffeeWarning = function(element) {
    if (element > 3) return ""
    else return "hidden"
  }
</script>
```

 ```html
 <!-- items/cars returns a list of cars in json format, display only 'audi' models -->
 <!-- GET items/cars='[ { "vendor":"bmw", "model":"M3" }, { "vendor":"audi", "model":"A5" } ]' -->
 <div data-model="cars" data-options='filterVendor' data-provider='[{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}]' >
   <p><a href="#/car-details/{{0.model}}">{{0.vendor}} {{0.model}}</a></p>
 </div>
 <script>
   ir.controller('cars').filterVendor = function(arr) {
     return arr.filter(item => item.vendor === 'bmw' ? true : false)
   }
 </script>
```
