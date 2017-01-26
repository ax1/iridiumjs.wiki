# ir.router()

Perform **custom code** when requesting a page. Override the default behaviour.

When a new page is requested, the address in the browser's location bar shows the page that will be downloaded (or processed). For instance:
- `http://localhost` is our starting page.
- `http://localhost/news` a FULL new page would be retrieved, loaded and displayed.
- `http://localhost/news/#/international` (note the #). The international page is downloaded and loaded INTO news page. This is the normal behaviour with iridium.
- `http://localhost/news/#/international`  if a custom router() has been implemented, the behaviour can be anything. In fact, it is a javascript function, so it can download pages, create custom html, perform filters, etc.   

> Note: you may also look at `html-routing` at reference. Simple routing can be done with the `<a href='...'>` tag but if you are comfortable with javascript, you can create all your routes in one separate .js file.  

## Usage

### ir.router(path)
- param **path**: the relative path of the router. The part of the url address after the #/ element.
- returns **router**: the router object for that path.

the router object contains the following methods:
- **configure(function)**: custom function to be executed when requested the path. This function usually contains ir.load() to request subpages (for instance, when the requested page is, in fact, a set of different pages to be loaded), or ir.controller.paint() to refresh existing views (for instance, when clicking on filter data buttons).

- **run()**: execute the router. The function defined in configure is now executed by passing the real queryString in the url. This queryString is not the javascript location.queryString, but it is the one we expect. Example: http://localhost/?id=2 (the javascript queryString and the real one are the same), http://localhost/#/items?order=size (the javascript queryString is "", while the real one is order=size).

- **remove()**: remove the router. Unless you call hundreds of subpages, you don't need to execute this function().


## Examples

```html
<aside class='visible'><aside>
<div><a href='#/international'>go to international news</a></div>

<script>
//when requesting http://localhost/index.html,
//two different pages are loaded into different containers
ir.router('').configure(()=>{
  ir.load('cnn/all','#layer-news')
  ir.load('cnn/sections','aside.visible')
})

//when requesting http://localhost/index.html#/international,
//the cnn/intl page is loaded into <div id="layer-news">
ir.router('international').configure(()=>ir.load('cnn/intl','#layer-news'))
</script>
```

```html
<h3>Router when template is in the page (therefore, not requested on demand)</h3>
<p>try F5 when url without any hash, all elements should appear</p>
<p>try F5 when url with the #/jeep hash. Only 1 element should appear (but not 0 elements)</p>
<p>this is useful for tabs, filter buttons</p>
<section data-model='cars1' data-provider='["scion","lada","jeep"]' data-options='filter'>
  <div>{{0}}</div>
</section>
<a href='#/jeep'>only jeeps</a>
<script>
ir.router('').configure(()=>ir.controller('cars1').paint()) //to allow history.back() to index page to be repainted properly
  ir.router('jeep').configure(()=>ir.controller('cars1').paint())
  ir.controller('cars1').filter=function(arr){
    if (!location.hash) return arr
    else return arr.filter(el=>'#/'+el===location.hash)
  }
</script>
```
