# data-event

Execute a CUSTOM function, when routing link `<a href="#/...">` is clicked. The function is executed AFTER the requested content is loaded.

This property is only intended for very special cases, when requesting an URL must execute more code than the normal code, the code must be executed after loaded (if before,use onclick attribute or event), and the page to be loaded cannot be modified to add that code (because is an inmutable third party page or mantained by another person/team).

Use cases:
* If the requested page contains its own html and js to be executed, just use `<a href="#/..">`
* If the requested page must execute content based on url parameters, use the same as above. In the requested page you can get the querystring parameters by using templates `{{$queryString:param}}` or javascript `ir.queryString(key)`
* If the requested page must execute the same code provided by you, add a function to your router constructor `ir.router(name, function)`
* If the link you click on must also execute another function , only for that link, add the [data-event](reference-html-data-event) property to that link.

### Example:

```html
<script>
  function suggestMore(){
    document.getElementById("layer-advanced").innerHTML="<button>...</button>";
  }
</script>
<!--Load data into "cars" container (convention)-->
<a href="#/services/cars?offset=100">list of cars</a>
<!--The first results (offset=0) will display more data-->
<a href="#/services/cars?offset=0" data-event="suggestMore">list of cars</a>

<div id="cars"></div>
```
