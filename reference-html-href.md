# href

The URL of the page (html,asp...) to be loaded. use only in `<a>` tags.

> Important: use **#/** before typing the URL.

Depending on the URL, this property has different results:

* **href='chapter3'**, default html behaviour. 'chapter3' is loaded into the browser.
* **href='#chapter3'**, default html behavior. The window cursor will go to id='chapter3' (document anchor).
* **href='#/chapter3'**, custom behaviour. The page 'chapter3' is loaded in background into the existing page. The existing page is not needed to be refreshed. When the content is downloaded and processed, it will be displayed in the window.


> See also data-target, data-container & data-event.


### Examples:

```html
<!-- load page into tag <section class="toy"> -->
<a href='#/toys/toy.php' data-target='section.toy'>load toy</a>
<!-- load page into (default) tag <??? id="toy"> , no data-target is required -->
<a href='#/toys/toy.php'>load toy</a>
```



```html

<!-- load page with querystring params -->
<a href='#/toys/toy.php?item=2244' data-target='section.toy'>load toy</a>
<!-- If server can decorate http requests, send params REST like -->
<a href='#/toys/toy/2244' data-target='section.toy'>load toy</a>
```



```html


<!-- Use custom data from the page (see {{}}) notation -->
<a href='#/toys/toy.php?item={{id}}' data-target='section.toy'>load toy</a>
```
