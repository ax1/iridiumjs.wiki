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
- set(key,value): update the model. Key can be simple (key="color") or complex (key="resources.3.color").
- add(key,value): add new value, when the object to add the value is an array. Key can be an index (key=0, add to beginning of array) or the index of a sub-object in the model (key=resources.0, add to the beginning of resources)
- delete(key): delete property (or item position if array)

## Examples

```javascript
const model=ir.model("car21");
const color=model.get("color");
model.add("owners.0","77338899V")
```
