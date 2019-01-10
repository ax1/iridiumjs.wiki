# data-index

When arrays, on each child element, mark the position in the model

This attribute is very useful to know the model element that triggers a call.  

> Note: this attribute is not set by developer when designing the template, the attribute is created in runtime when generating the view. The developer can use the method controller.model.indexOf(element)[reference-js-controller] to get the position

### Syntax (automatically generated):


### Examples:

```html
<!--mark first car -->
<div data-model="cars" data-provider='[{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}]'>
  <p>
    <a class="{{firstCar(this)}}" href="#/car-details/{{0.model}}">{{0.vendor}} {{0.model}}</a>
  </p>
</div>
<script>
  ir.controller('cars').firstCar = function(el) {
    if (this.model.indexOf(el) === 0 ) return 'best-car'
    else return ''
  }
</script>
```

### See also

[ir.controller()](reference-js-controller)
