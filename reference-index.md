# iridium HTML

The HTML features can be split into ROUTING features and TEMPLATE features.

## Routing features (attributes):
* [href]reference-html-href)
* [data-target]reference-html-data-target)
* [data-container]reference-html-data-container)

## Template features (attributes & {{}} notation)
* [data-bind]reference-html-data-bind)
* [data-model]reference-html-data-model)
* [data-provider]reference-html-data-provider)
* [variable'{{}}' notation]reference-html-variable)

---

# iridium JAVASCRIPT

## main javascript object

**ir**: the javascript object. This is the equivalent to $ in JQuery.

**iridium**: the same as **ir**. Use ir (faster to. write) or iridium (to remind you the library name) as you like

**[yourAlias]**: if you prefer to use your own alias, just add var yourAlias=ir, after the library is loaded.

## iridium  public variables and methods:
* [ajax](js/ajax) , easiest way to execute a generic ajax call.
* [ajaxForm](js/ajaxForm) , call ajax request by passing just the form name.
* [controller](js/controller), get the controller in the MVC pattern. Configure, send CRUD requests, update the view, etc.
* [getFormData](js/getFormData) , return the form parameters in JSON format.//TODO ANGEL check if jquery replacement, or change to formData()
* [queryString](js/queryString) , get the real querystring from the url in address bar.
* [load](js/load) , load an http page in background.
* [model](js/model) , the smart object containing the data. Changes in the model will update the view and vice-versa.
* [security](js/security) , keep status of authentication, security items.
* [session](js/session) , manage some session data on the client side.
* [router](js/router) , get a router object, configure, run.
