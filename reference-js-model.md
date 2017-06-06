# ir.model()

Get a model (MVC pattern). This object is the container of the data to be exchanged between the web  page and the server.

Note that this method is only a shortcut to ir.controller(name).model. Note also that the model is not usually accessed directly because this is already done when modifying data in the web page (the view).


## Usage

### ir.model (name)

- param name: the name of the controller=view(template)=model

- returns: a model, containing the real javascript object, and method to get and set values.


useful methods and properties:
- obj: the real javascript object or array
- get(key): get the value. Key can be simple (key="color") or complex (key="resources.3.color").
- set(key,value): update the model. Key can be simple (key="color") or complex (key="resources.3.color"). It returns a promise(controller) if async code is needed.
- add(key,value): add new value, when the object to add the value is an array. Key can be an index (key=0, add to beginning of array) or the index of a sub-object in the model (key=resources.0, add to the beginning of resources). It returns a promise(controller) if async code is needed.
- delete(key): delete property (or item position if array). It returns a promise(controller) if async code is needed.
- indexOf(element): given an HTML element, and if the model is an array, it returns the model item position

## Examples

```javascript
const model=ir.model("car21");
const color=model.get("color");
model.add("owners.0","77338899V")

//async example. The controller has autosave enabled
//so a call to update the content is executed. After done,
//a call is performed to notify other users.
//If syncronously executed the users 'could' retrieve invalid data from the backend
model.set("status","disabled").then(controller => notifyOtherUsers()).catch(err => {})
```

```html
<!--mark first car -->
<div data-model="cars" data-provider='[{"vendor":"bmw","model":"M3"},{"vendor":"audi","model":"A5"}]'>
  <p>
    <a class="{{firstCar(this)}}" href="#/car-details/{{0.model}}">{{0.vendor}} {{0.model}}</a>
  </p>
</div>
<script>
  ir.controller('cars').firstCar = function(el) {
    if (this.model.indexOf(el) === ) return 'best-car'
    else return ''
  }
</script>
```
