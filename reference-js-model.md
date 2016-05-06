# ir.model()

Get a model (MVC pattern). This object is the container of the data to be exchanged between the web  page and the server.

Note that this method is only a shortcut to ir.controller(name).model. Note also that the model is not usally accessed directly because this is already done when modifiyng data in the web page (the view).


## Usage

### ir.model (name)

- param name: the name of the controller=view(template)=model

- returns: a model, containing the real javascript object, and method to get ans set values.


useful methods and properties:
- obj: the real javascript object or array
- get(key): get the value. Key can be simple (key="color") or complex (key="resources.3.color").
- set(key, value): update the model. Key can be simple (key="color") or complex (key="resources.3.color").

## Examples

```javascript
var model=ir.controller("car21");
var color=model.get("color");
```
