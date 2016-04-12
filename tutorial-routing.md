[go to main page](Home) | [go to reference](reference-index)

# Load HTML dynamically. Routing.


In normal HTML, when a page is requested, the server sends back the full html pages and resources. Instead, you can load the first page into your browser, and when more functionality is requested, **smaller pages are loaded dynamically**. The loading-routing feature is triggered whenever the url changes, and a hashed (#/) url (http://example.com/#/details) is set in the browser's location bar.

> Please note the difference between **#/** and **#**. **#/** is for routing html pages, while **#** is the standard html to navigate inside the same page. Both features are valid.


By loading html/js parts instead of full pages, the development process is much easier, since each page contains just the data it was created for. The user experience will be also better, since loading the content inside a page is much faster than loading the full page.


**Example 1:**

When using plain HTML on a link, a lot of stuff is downloaded, and the browser page is refreshed. This is not the best option in terms of performance (heavy load) and user experience (page refreshed or new tab).

```html

<!-- NORMAL HTML, when clicked, details.html will be loaded,
 BUT this page should have a <head>, <body>, navigation bars, footer,etc...-->
<a href="details.html">details</a>
```
You can create a smaller (and easier to maintain) details page, containing just what you want to render (see templates later), and then, when clicking on the link tag, the minipage will be loaded silently into your browser,and then displayed. The HTML syntax is the same, but typing '#/' before the page to be loaded. Note that href="#/...", this way, the html anchors can also be used (href="#details" would focus to `<div id="details"></div>`)

```html

<!-- ENHANCED HTML, when clicked, an smaller details.html will be loaded in background while
 the full page is not refreshed (the page is loaded into the default container (id="data-container)"--->
<a href="#/details.html" data-target="#details">details</a>
<!-- if no data-target is defined, the default container will be an id layer with the same name <div id="details" -->
<a href="#/details">details</a>
```


**Example 2:**

We want to load page "details" (a dynamic server page, not just html page), into a div container in our page.The  data-target property is optional, but if the name of the target is different than the href, it is mandatory. Our initial HTML page would be:

```html

<!--before clicking on details target #main is empty-->
<a href="#/details" data-target="#main">details</a>
<div id="main"></div>
```
once the link is clicked, the details page content is loaded into the #main container. This is a CSS selector indicating that the container is the id="main", any css selector can be used to target the container (examples: "main>div", ".main", etc)


```html
<!-- after clicked on link, #main is filled with the content in details page-->
<a href="#/details"  data-target="#main">details</a>

<div id="main">
    <div>User: <span>John<span></div>
    <div>Email: <span>John@acme.com<span></div>
</div>
```

**Example 3:**

Sometimes, when a page call must load several subpages in the same call, an ad-hoc **router** is executed. The router can load either a single page or a set of several pages, just with the same identifier. The router can even execute javascript code before loading the pages (to execute code after the pages are loaded, you can write javascript code inside that pages). If no router is configured, the default routing process is executed (that is, if "#/details" is called, the "details" page is requested to the server).

```html

<!--when clicking, the "details" router is called-->
<a href="#/details">details</a>
<div id="main"></div>
<div class="company"></div>

<script>
//configure details router
ir.router('details').configure(function(){
    //alert("javascript code can be executed here");
    ir.load('user_details.html',"#main");// load user into <div id="main"/>
    ir.load('company_details.html',".company");//load company into <div class="company"/>

});
</script>
```

**Example 4:**

Finally, for very special cases, when you want all the links to an url behave similar, but one of the links must execute more code, you can use the data-event property, and set a function name to be executed

```html
<a href="details.html" data-target="#details" data-event="customFunction">custom link</a>
```

***

## Sending parameters to routers

Two scenarios:

* if your server can handle REST like urls, just use the REST pattern (I.e.: "...#/details/1123")
* Otherwise, add parameters to the url like a querystring (I.e: "...#/details?user=1123)


Example 1:

A simple routing.

```html


<a href="#/details.html?user=1123">details</a>
<a href="#/details/1123">details</a>
```

Example 2:

Using dynamically loaded parameters.

```html


<a href="#/details.html?user={{id}}">details</a>
<a href="#/details/{{id}}">details</a>
```


Example 3:

Using a customized router.

```html


<a href="#/details.html?user=1123">details</a>
<script>
    ir.router("details.html").configure(function(querystring){
        ir.load(details.html+querystring);
    });
</script>
```



[go to main page](Home) | [go to reference](reference-index)
