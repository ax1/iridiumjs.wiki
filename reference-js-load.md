# load()

Load web content (full http pages, js pages, http snippets, etc...) into the current page, by using the JQuery.load() method. 

### load(url,[selector],[callback])

**url**: relative or absolute url. The address of the resource to be loaded.

**selector**: CSS selector of the element to be the container of the content.

**callback**: custom function to be executed AFTER the content has been loaded. 


### Examples

```javascript
//load a details page into default container (<div id="..." data-container></div>)
ir.load('model/XJ5');
//load a details page into an existing container
ir.load('model/XJ5','.layer-main section');
//load a details page into an existing container and add a function to be called after loaded
ir.load('model/XJ5','#details',function(){alert('loaded');});
```