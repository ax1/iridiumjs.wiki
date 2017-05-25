# data-options

Enhance the template with useful add-ons. Currently, `autorefresh` and `autosave` are implemented but more options can be available via extensions in  future releases.

This property is also useful when the model is an array of items, and we want to sort, filter, or modify the existing ones.

### Syntax:

`<tagName data-model='...' data-options='option1 [| option2 | option3 |...]' >`

Note that data-options is always related to a data-model attribute.

Available options:

- `autorefresh`: update automatically the content from the server every 1 second. This option is useful when not using webSockets and the content must be refreshing continuously.

- `autosave`: save automatically the data (model) in the server when a change has occurred. For instance when typing in an input field, and two-way data binding is activated, the model is changing, so the updates are sent to the server. This option is really useful to emulate native apps behaviour, instead of adding a `save` button when the content changes.

- customArrayFunction: name of a function created by user, to return a new list of items, by keeping the original array unchanged. The function has to be defined in the controller. The input param is the array of items. This function should return a new array of items (the filtered or sorted array).

 Creating a function like this is very handy, for instance, in `<select>` tags, when the server returns a list of options and we want to filter another view based on the selected option.

Note: if you want to add an item, for instance, when a tag is `<select>` and we need a first default `<option>` use the customMethods parameter in the ir.controller().configure() method. See [tutorial-lists]

### Examples:

```html
<!--When the user changes the flag name,
 the resource flag will be updated in the server-->
<div data-model='flag' data-provider='services/flag/{{id}}'
 data-options='autosave'>
  <div>{{name}}</div>
  <div><input name='flagName' value='{{name}}'></input></div>
</div>
```

```html
<!--The web page will always have the latest list from the server,
no need to request for new flags-->
<div data-model='flags' data-provider='services/flags'
 data-options='autorefresh'>
  <p>{{0}}</p>
</div>
```

```html
<!--Filter list of items-->
<div data-model="cars" data-provider='[{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}]' data-options='filterByVendor'>
<p><a href="#/car-details/{{0.model}}">{{0.vendor}} {{0.model}}</a></p>
</div>
<script>
  ir.controller('cars').filterByVendor = function(arr) {
    const vendor = document.querySelector("select[data-model='cars-filters']").value
    if (!vendor) return arr
    else return arr.filter(item=>item.vendor===vendor?true:false)
  }
</script>
```

```html
<!-- filter and then sort a list -->
<li data-model='books' data-options='filter|sort' data-provider='["haskell.pdf","clojure.pdf","elixir.word"]'>
  <ul>{{0}}</ul>
</li>
<script>
ir.controller('books').filter=function(arr){return arr.filter(el=>el.contains('.pdf'))}
ir.controller('books').sort=function(arr){return arr.sort()}
</script>
```

### See also

[ir.controller()](reference-js-controller)
