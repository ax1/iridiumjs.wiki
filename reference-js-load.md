# load()

Load web content (full http pages, js pages, http snippets, etc...) into the current page.

### load(url,[container])

**url**: relative or absolute url. The address of the resource to be loaded.

**container**: CSS selector of the element to be the recipient of the content.

**returns: promise**

### Examples

```javascript
//load a details page into default container (<div id="..." data-container></div>)
ir.load('model/XJ5');
//load a details page into an existing container
ir.load('model/XJ5','.layer-main section');
//load a details page into an existing container and add a function to be called after loaded
ir.load('model/XJ5','#details').then(function(selector){alert('loaded');});
```
