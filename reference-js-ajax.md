# ajax()

call a service asyncronously and returns a javascript [promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

### ajax(url,[method],[payload]) returns promise

**url**: relative or absolute url

**method**: HTTP valid method:get post put delete ...

**payload**: object containing parameters to be sent with the url

**returns**: promise object


### Examples

```javascript
//get content from url
ir.ajax('products/33AF81');
//querystring is also allowed
ir.ajax('products/33AF81?filter=monthly');
//send params as an object
ir.ajax('products/33AF81','get',{filter:'monthly'});
//perform an action (callback) after the response has arrived
ir.ajax('products/33AF81').then(function(){alert('arrived')});
```
