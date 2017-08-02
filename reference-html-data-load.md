# data-load

Load a page inside a container.

This attribute is very useful to create a complex page base on a set of small pages. It is like composing a page from other pages so the size of the resulting page can be very large while still manageable.

Example:

```html
  <div data-load="user-summary.html"></div>
```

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
