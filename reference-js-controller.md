# ir.controller()

Get a controller (MVC pattern). This object contains all the logic to retrieve data from the server, load the data into a model object, and paint the data in the related template. The controller also reacts to events generated in the template (if a input file has changed , it will update the model, and if a "save" button is pressed, it will send the updated model to the server).


## Usage

### ir.controller (name)

- param name: the name of the controller=view(template)=model

- returns: a controller object, containing the model and the methods to perform REST calls against the server.

The controller object most useful methods and properties are:
- **configure (urlOrObject, customEvents,options):** configure the controller with the url or service to synchronize data. When configuring, first retrieve data from the server and then call the Template to insert the data into the web page. The configure call is usually added in the same page containing the template. This configure call can be ommited if you configure the service by using the [data-provider](reference-html-data-provider) tag in the template.

  -  param urlOrObject: the url address of a REST service. A javascript object or array can also be used as source of data. To allow offline mode and temporary data, the localStorage and sessionStorage can also be used as url addresses.

  - param customEvents: an object containing a set of functions to be executed AFTER the REST service call has been processed (note: if functions has to te called before the rest call, just add a javascript statement before the call to the rest service. This param is only intended for functions to be executed after). format: `{create:[functionOK, functionError], read:[...], update:[...], delete:[...]}`.

  - param options: list of custom options for that controller. If two options or more, separate them with an space character. Allowed options are:
    - `autorefresh`: update automatically the content from the server every 1 second. This option is useful when not using webSockets and the content must be refreshing continuously.

    - `autosave`: save automatically the data (model) in the server when a change has ocurred. For instance when typing in an input field, and two-way databinding is activated, the model is changing, so the updates are sent to the server. This option is really useful to emulate native apps behaviour, instead of adding a `save` button when the content changes.


- **model**. The container of the real data to be exchanged. This object is generally not useful since the library already process internally the changes in the model.

- **create(), read(), update(), delete()**. Internal methods of the controller to perform REST calls. create=POST, read=GET, update=PUT, delete=DELETE.

- **customFunction()**. Custom functions can also be added directly to the controller.
## Examples

 Create a page to be processed in the client side. Note that only the custom functions you really need are implemented. Note also that you can use a different function depending on a success response from the server, or if an error is retrieved.


```html
 <div data-model="car21" data-provider="services/cars/21">
   <p>change name: <input name="carName" value="{{name}}"/></p>
   <p>
     <button onclick="{{update()}}">save</button>
     <button onclick="if(checkBefore()){{delete()}}">delete</button>
   </p>
 </div>

 <script>
     ir.controller("car21").configure("services/cars/21",
       {
         update:[
           function(controller){alert("updated");window.history.back();},
           function(controller){alert("error");}
         ],
         delete:[
           function(){alert("the item was deleted");window.history.back();},
           function(){alert("error");}
         ]
         //create and read could also be implemented
       }
     );
 </script>
```


This new example shows real time reaction to changes. The user does not need to check for updates or click on a button to save new data. The `data-options` property improves the user experience, while keeping the code really clean and small for the developers.

```html
<!--html only,
the controller object will take the options from the template-->
 <div data-model="car21" data-provider="services/cars/21"
 data-options="autosave autorefresh">
   <p>change name: <input name="carName" value="{{name}}"/></p>
   <p>current owner: {{owner}}</p>
   <p>bid timeout: {{time}}</p>
 </div>
```

```html
<!--js only,
the controller object will configure the url and the options-->
 <div data-model="car21">
   <p>change name: <input name="carName" value="{{name}}"/></p>
   <p>current owner: {{owner}}</p>
   <p>bid timeout: {{time}}</p>
 </div>
 <script>
  ir.controller("car21").configure("services/cars/21",null,"autosave autorefresh"));
 </script>
```


Add a javascript object as the data provider. Useful when testing or when a pure client-side data is needed.

```javascript
var myCar={name:"mini clubman", color:"red"};
ir.controller("car21").configure(myCar));
```


Create an offline application. Data will be saved locally (in the user's device). This data could be saved later to the server on demand or periodically, but the user can play the application even if there is no internet connection.

```javascript

ir.controller("tasks").configure('locaStorage/myTasks'));
//the tasks should be loaded in the template <div data-model='tasks'>

```

Add a custom function. This fucntion can later be called by a button.
```html
<!-- call a custom function-->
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
