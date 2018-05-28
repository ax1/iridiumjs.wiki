# iridium HTML

The HTML features can be split into ROUTING features and TEMPLATE features.

## Routing features (attributes):
* [data-container](reference-html-data-container), the default element to host a loaded page.
* [data-load](reference-html-data-load), load several subpages into a parent page when loaded.
* [data-event](reference-html-data-event), function to be executed after a page is loaded by clicking only this link.
* [data-target](reference-html-data-target), css selector of the container to be the host of a loaded page.
* [href](reference-html-href), a link to a page to be loaded when clicked.

## Template features (attributes & {{}} notation):
* [data-bind](reference-html-data-bind), hidden property for synchronizing inputs, selects and so on.
* [data-model](reference-html-data-model), name of the template, model and controller, to contain the functions, data, and html.
* [data-options](reference-html-data-options), autorefresh, autosave and some other handy options
* [data-provider](reference-html-data-provider), URL (or object)of the REST service to create, read update delete (CRUD) resources.
* [variables:'{{}}' notation](reference-html-brackets), add dynamically loaded data to html elements.
* [pipes](reference-html-pipe), post-process data for filtering, formatting
* [templates summary](reference-html-templates), examples of different ways to implement templates.


# iridium JAVASCRIPT

## main javascript object

**ir**: the javascript object containing the library functions.

**iridium**: the same as **ir**. Use ir (faster to write) or iridium (to remind you the library name) as you like.

**[yourAlias]**: if you prefer to use your own alias, just add var yourAlias=ir, after the library is loaded.


## iridium  public variables and methods:

### Related to iridium:

* [controller](reference-js-controller), get the controller in the MVC pattern. Configure, send CRUD requests, update the view, etc.
* [model](reference-js-model) , the smart object containing the data. Changes in the model will update the view and vice-versa.
* [router](reference-js-router) , get a router object, configure, run.
* [security](reference-js-security) , keep status of authentication, security items.

### General purpose functions:

* [ajax](reference-js-ajax) , easiest way to execute a generic ajax call.
* [event](reference-js-events) , generic publish/subscribe event system on top of DOM events.
* [load](reference-js-load) , load an http page in background.
* [queryString](reference-js-queryString) , get the real querystring from the url in address bar.
* [run](reference-js-run) , safer alternative to eval().
* [session](reference-js-session) , manage some session data on the client side.
