# Events. Synchronize with server, change data, user actions.

In this chapter you will learn:

* use the built-in methods to perform operations easily.
* how to extend the iridium behavior with your custom functionality.

Depending on your skills and your preferences:

* for a first, quick design, just use the built-in methods in the `ir` object.
* if your skills are limited, you'd prefer to type normal functions and then use ir.methods.
* if you like to type html, best is to add your method calls inside the template.
* if you like to separate presentation from functionality, you probably add the custom functions when configuring the controller.


This library already performs some standard events built-in, so there is no need to type custom code to manage the data in the template.

```html
<div data-model="details">
    <div><input name="name" value="{{name}}"</span></div>
    <div><button onclick="{{update()}}">save</button></div>
    <div><button onclick="{{delete()}}">delete</button></div>
</div>
```


Sometimes, a custom method must be performed. If the operation to be executed doesn't need to wait for a response from the server, you can write your own javascript functions the same as if you were not using iridium.


Example:


```html
<!-- update a custom object-->
 <div data-model="cars" data-provider="services/cars">
    <div>
      <div onclick="addToFavorites(event)">0.name</div>
    </div>
 </div>
 <script>
 var favorites={};
 function addToFavorites(event){
   var favorite=event.target.innerHTML
    if (favorites[favorite]){
      favorites[favorite]=1;
    }else{
      favorites[favorite]=favorites[favorite]+1;
    }
  }
 </script>
```

The iridium library can be used as a standard library so you can type javascript code without restrictions to perform any operation.


```html
 <!-- custom function to update another data by using iridium -->
  <div data-model="cars" data-provider="services/cars">
     <div>
       <div onclick="addToFavorites({{0.name}})">0.name</div>
       <div onclick="addToFavoritesEasy(event)">0.name</div>
     </div>
  </div>
  <script>
  function addToFavorites(name){
    //update the model favorites, iridium will update that view
    var favorites=ir.model("favorites");
    favorites.set(name, favorites.get(name)+1);
   }
   function addToFavoritesEasy(name){
    //this method is only to show that normal javascript event handling is allowed
    var name= event.targer.innerHTML;
    addToFavorites(name);
   }
  </script>
```

But, what happens if we want to update favorites directly in the server?. Let's change the example a little bit.


```javascript
  //--update in the view and in the server --//
   function addToFavorites(name){
     //update the model favorites, iridium will update that view
     var favorites=ir.model("favorites").model;
     favorites.set(name, favorites.get(name)+1);
     //now update favorites in the server
     ir.controller("favorites").update();
    }
```

   A last step, wait to the server response

```javascript
   <!-- update in the view and in the server, wait for response -->
    function addToFavorites(name){
      //update the model favorites, iridium will update that view
      var favorites=ir.controller("favorites").model;
      favorites.set(name, favorites.get(name)+1);
      //now update favorites in the server
      ir.controller("favorites").update().then(
       function(controller){alert("updated");},
       function(controller){alert("server could not update favorites");}
      );
     }
```

The latter example demonstrates that iridium operations with the server return javascript **[promises](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise)**, so we can add our functionality after the operation was success or error.

While the above examples are ok for a quick design, the cleanest way to implement custom methods is by configuring the controller. There are two flavors, the html flavor and the javascript flavor. People who like html tagging will prefer the first one while the javascript guys will use the second one.


## Configuring events: the html way

In this example, we configure the controller address (data-provider) and the events in the html.
After updating, if the response of the server is ok, the functAfterOK is executed, but if server answers error, the second function is executed.
Before deleting, a double-check method is executed.


```html
<div data-model="car21" data-provider="services/cars/21">
  <p>change name: <input name="carName" value="{{name}}"/></p>
  <p>
    <button onclick="{{update()}}.then(funcAfterOK, funcAfterError)">save</button>
    <button onclick="if(checkBefore()){{delete()}}">delete</button>
  </p>
</div>
```


## Configuring events: the javascript way

All the javascript functions can be added when configuring the controller, or by using the extend() method. Note that the custom functions have the controller object available as parameter, and therefore, the model object as well. If the 'custom' word is prefixed to the function name, this will override the default built in function, but you can still use the built-in name in the template.


```html
<div data-model="car21" data-provider="services/cars/21">
  <p>change name: <input name="carName" value="{{name}}"/></p>
  <p>
    <button onclick="{{update()}}">save</button>
    <button onclick="if(checkBefore()){{delete()}}">delete</button>
  </p>
</div>
<script>
    function checkBefore(){
      //do whatever
      //this function could be also been replaced by a customDelete() function.
    }
    ir.controller("car21").configure("services/cars/21",
      {
        async customUpdate(){
          try{await this.update();alert("updated")}
          catch(err){alert("error")}
        }
      }
    );
</script>
```
## custom functions

For special cases, you can attach custom functions to controllers (even if they are not configured yet), and then they can be called from the template like {{customFunction()}}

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

## Real time built-in features. load and save data automatically.

While adding custom events is as easy as playing tic-tac-toe, some code or configuration must be written. This programming time is the most valuable and scarce resource for a developer, so why not to save your time by allowing to configure real time events just with few keywords.

`autorefresh` and `autosave` are two options that may be useful for you, when the app must respond to changes quickly.

- `autorefresh` will update the content from the server (no need to implement your own pull).

- `autosave` will save the data to the server when the data has changed (no need for the user to press any 'save content' button).

As with other functionalities, you can either add these options by using the HTML way or the Javascript way. Check reference in [data-options atttribute](reference-html-data-options) and in [ir.controller().configure(...options...)](reference-js-controller) for more information. Two examples are displayed to show how easy is to configure real time capabilities without coding and without using websockets.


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
  ir.controller("car21").configure("services/cars/21","autosave autorefresh"));
 </script>
```

> Tons of examples about customizing the controller with functions can be found at [controller](reference-js-controller)
