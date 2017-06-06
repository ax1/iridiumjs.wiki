# Model-View-Controller. Display, get, save data.

---

[MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) (mode-view-controller) pattern refers to separate data (Model), presentation of data (View), and flow/manage of data (Controller) whenever an application with user interface is created.

Let's explain these concepts:

#### When developing the application:

* **Model**. Javascript empty object (skeleton of data). Example: var model = {id: 383750, user: "", age: 21}. Definition of a data structure. This is the equivalent of a java class or a c++ struct.

* **Template (view)**. HTML structure containing custom attributes and expressions, to allow loading, displaying and saving data with the server.

* **Controller**. Javascript code to load data from the server to the model, and save new/updated data from the view, to the model, and then (if requested) to the server. The controller can also contain custom methods, or even override the defaults methods. The default controller has some pre-set methods to allow CRUD operations (create a resource, read, update and delete).

#### When running the application:

* **Model**. Javascript object loaded with real content. Example: var model = {id: 1188, user: "frank", age: 33}.

* **View**. The HTML template processed, with real content loaded from the model and synchronized with it.

* **Controller**. This object has been configured with the URL to get/set data. The controller responds to events. For instance, if a "save" button is pressed, the controller updates the model, and performs a REST PUT against the server (to upload the data from the model).

Any HTML page can contains none, one or several models-views-controllers.

## Example: Create an html page to get a car list and details from the server

### Step 1: understand the model structure:

The server contains data, that you want to load into an HTML page. This data can be stored as XML, JSON, plain text, etc. The server has to send that data into JSON format, typically after a REST call. Once the JSON is parsed as javascript object, this object becomes the model.


```javascript

// model 'details' (object)
var details={
    name:honda,
    color:black,
    size:10,
    id:3327
}

// model 'relatedItems' (array)
var relatedItems=[
    {name:'chevrolet':data:'[uri]'},
    {name:'bmw':data:'[uri]'},
    {name:'ford':data:'[uri]'}
]

```

> IMPORTANT: You don't have to create these objects, they are created automatically (when the template requested any value or when the server sends the data).



### Step 2: create the templates(s) (HTML):

We have typed the following templates, the variables inside "{{}}" belongs to fields in their related models. Please note the **'data-model' attribute**. This name is the same for the model, the controller and the template. A translation function t(key) is also provided  
as a pipe to demonstrate that the template can contain not only data from the model but also execute some functions.  


```html

<div data-model='details'>
    <div>{t('name')}<span>{{name}}</span></div>
    <div>{t('color')}<span>{{color}}</span></div>
    <div>{t('size')}<span>{{size}}</span></div>
</div>

<div data-model='relatedItems'>
    <div><a href="{{0.data}}" >{{0.name}}</a></div>
</div>
```
As you can notice, this is just valid HTML tags & attributes (HTML5 compliant). There is no need to learn new syntax when typing html, just use data-model, and dynamic content into '{{}}'.


Nomenclature of a template:

* <div data-model='model-name'... The template name, this name must be the same for the template and the controller
* {{color}} binds the color property to the model
* {{'color'}}} returns the string 'color'


### Step 3: bind data between server and web page:

The data to be painted will be retrieved by calling a URL in the server.

The url can be:
- a relative address to a service in the same domain of the web application `services/cars`
- localStorage or sessionStorage for offline services (these objects will behave as a service) `locaStorage/cars`
- a javascript object for temporary data `{id:1234,vendor:"cadillac"}`  


Two flavours for binding the service with the data, either HTML based or javascript based:

#### OPTION A: BY USING HTML (the easiest way!)

Just add `data-provider` property to the template definition. data-provider can be a fixed url or a dynamic url (by using {{}} ). You can also add a javascript object or array as the provider. Just use the JSON representation of the object.

```html

<div data-model='details' data-provider='cars/3327'></div>
<div data-model='relatedItems' data-provider='cars/{{details:id}}/related'></div>
<div data-model='friends' data-provider='["Timon","Pumba"]'></div>
```

* Use a static or dynamic url when a REST service is available.

* Use a JSON object when the data is provided by the server when requested (by using ASP, Servlet, PHP or similar), or when the REST service is not implemented yet.

#### OPTION B: BY USING JAVASCRIPT (more power!)

 We will use the **controller** object, to configure that URL. Once the controller is configured, the template is filled with real content (the view). Before the controller is configured, you can execute any javascript code (to create a custom url , to display that a huge amount of data is about to be loaded, etc), and then, call the configure() method.


```javascript

//configure controller for details
ir.controller('details').configure('cars/3327');
//configure controller for related items
ir.controller('relatedItems').configure('cars/3327/related');
```

Instead of **using a URL** for retrieving data from the server, you **can also use a javascript object or array** for configuration. This feature is quite useful when developing the template and want to try some tests, when the server URL is not ready yet, or when  you want to synchronize a javascript object with your html (for animating the view, for updating content when the user is clicking on a counter, etc). The object can be provided as javascript object or as JSON String.

```javascript
myDetails={}; myDetails.name='john'; myDetails.age=21;
//configure controller for details
ir.controller('details').configure(myDetails);


```
### Step 4: interact with the server

The controller contains 4 REST methods to be called to the server: create(), read(), update and delete().
Call the methods the same way as getting data, by using the {{}} notation.

```html
<div data-model="details">
    <div><input name="name" value="{{name}}"</span></div>
    <div><button onclick="{{update()}}">save</button></div>
    <div><button onclick="{{delete()}}">delete</button></div>
</div>
```


---

## Complex templates

Several templates can be added in the same page. They can be independent templates, or nested templates. Check [reference templates](reference-html-templates.md) for examples. Basically, you can insert templates inside parent templates.
The {{variable}} inside a template takes data from his model, except but the template definition tag (the tag containing the <code>data-model</code> attribute).

```html
<!-- nested templates
     data-provider gets the address ID from user-detals object
     street, number and code are related to user-details-address object
-->
<section data-model="user-details" data-provider="users/details">
  <p>{{name}}</p>
  <p>{{surname}}</p>
  <div data-model="user-details-address" data-provider="locations/{{address}}">
        <p>Street: {{street}}</p>
        <p>Number: {{number}}</p>
        <p>Postal code: {{code}}</p>
  </div>
</section>
```

## Getting data from other models

When you need to get data from another model different than the current one, you can use the {{anotherModel:key}} syntax. You can also get data from useful objects as queryString or sessionStorage. See [reference-html-brackets] for more details.

```html
<div data-model="details-{{queryString:id}}">
    <div><input name="name" value="{{name}}"</span></div>
    <div><img src='{{resources:imageURL}}'/></div>
</div>
```
