# iridium HTML

The HTML features can be split into ROUTING features and TEMPLATE features.

## Routing features (attributes):
* [data-container](reference-html-data-container)
* [data-event](reference-html-data-event)
* [data-target](reference-html-data-target)
* [href](reference-html-href)

## Template features (attributes & {{}} notation)
* [data-bind](reference-html-data-bind)
* [data-model](reference-html-data-model)
* [data-provider](reference-html-data-provider)
* [variables:'{{}}' notation](reference-html-brackets)
* [templates summary](reference-html-templates.md)

---

# iridium JAVASCRIPT

## main javascript object

**ir**: the javascript object. This is the equivalent to $ in JQuery.

**iridium**: the same as **ir**. Use ir (faster to. write) or iridium (to remind you the library name) as you like

**[yourAlias]**: if you prefer to use your own alias, just add var yourAlias=ir, after the library is loaded.

## iridium  public variables and methods:
* [ajax](reference-js-ajax) , easiest way to execute a generic ajax call.
* [ajaxForm](reference-js-ajaxForm) , call ajax request by passing just the form name.
* [controller](reference-js-controller), get the controller in the MVC pattern. Configure, send CRUD requests, update the view, etc.
* [ajaxForm](reference-js-ajaxForm) , call ajax request by passing just the form name.
* [executeFunction](reference-js-executeFunction) , safer alternative to eval().
* [getFormData](reference-js-getFormData) , return the form parameters in JSON format.//TODO ANGEL check if jquery replacement, or change to formData()
* [queryString](reference-js-queryString) , get the real querystring from the url in address bar.
* [load](reference-js-load) , load an http page in background.
* [model](reference-js-model) , the smart object containing the data. Changes in the model will update the view and vice-versa.
* [security](reference-js-security) , keep status of authentication, security items.
* [session](reference-js-session) , manage some session data on the client side.
* [router](reference-js-router) , get a router object, configure, run.
