# ajax()

Call a service asynchronously and return a javascript Promise with the content. The call is done by using the [fetch()](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) API.

### ajax(url [,options]) returns Promise

**url**: relative or absolute url

**options**: http method, headers, payload, credentials, etc. See [fetch init](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch)

**returns**: Promise object. Depending on the content-type of the response, the returned response can be a string (when text/plain), an object (when application/json)...or even a blob.


### Examples:

```javascript
// get content from url
ir.ajax('products/33AF81')

// querystring is also allowed
ir.ajax('products/33AF81?filter=monthly')

// send a header token (useful for REST API calls)
const headers = new Headers()
headers.set('Authorization': token)
ir.ajax('products/33AF81', { headers })

// perform an action (callback) after the response has arrived
ir.ajax('products/33AF81')
  .then(text => alert(text))
  .catch(e => console.error(e))

// same as before but in async/await format
try {
  alert (await ir.ajax('products/33AF81'))
} catch(e) {
  console.log(e)
}

```
