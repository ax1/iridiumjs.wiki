# data-load

Load a page inside a container. Allow modularity on HTML pages.

This attribute is very useful to create a complex page based on a set of small pages. It is like composing a page from other pages so the size of the resulting page can be very large while still modular.

To prevent unwanted errors when developing, the attribute accepts either the `url` or the `#/url` (the format for routing URLs).

| data-load  | Real URL   |
|---|---|
|(current page)|https://acme.com/clients/index.html|
|'test.html'|https://acme.com/clients/test.html (same folder)|
|'#/test.html'|https://acme.com/clients/test.html (idem, routing notation)|
|'../test.html'|https://acme.com/test.html(relative url)|
|'//test.html'|https://test.html(absolute URL, https inherited from base page)|
|'//google.com'|https://google.com (external page, https inherited)|
|'http://google.com'|http://google.com (exact URL, note http)|

## Examples:

Add a child page when loading the main page

```html
  <div data-load="user-summary.html"></div>
```

Full example of clean index page, based on four independent, easy to test, subfiles

```html
<html>
  <head></head>
  <body>
    <header data-load="menu.html"></header>
    <section id="toc" data-load="table-of-contents.html"></section>
    <section id="content" data-load="content.html"></section>
    <footer data-load="footer.html"></footer>
  </body>
</html>
```
