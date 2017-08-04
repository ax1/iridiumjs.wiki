# Security

> Do not forget to use HTTPS always, this prevents most security issues.

## Fast way of authentication & authorization

This method is useful for development, but for production apps you should use a more robust solution (for production, forbid accessing the headers and cookies with javascript, then the third parties plugins can be used safely).


 ```javascript
 // after calling the login process (i.e: by using a form POST)
fetch('login.html')
  .then(res => ir.security().setAuthenticated(res.headers.get("Authorization")))
  .catch(err => console.error(err))
 ```

## Prevent XSS attacks

> Do not trust on data in the client, it can be easily modified by rogue code. Put 99% of data validation/sanitizing/escaping in the server code, before storing content in the database, and before sending data to users.

By default, the library do not allow to inject javascript or HTML tags, so your app is secure without worrying on securing the content. The creation of HTML code is already done in the templates, and the insertion of content is done by using innerText.

If you really want to generate HTML for content, first use a proper js library for sanitizing text, then use a function or pipe to process the content.

 ```html
 <div data-model="user-data">{{toHTML(this, data)}}</div>
<script>
  ir.controller('user-data').toHTML = function(el,text) {
    el.innerHTML= text.replace('#@$','<')
  }
 </script>
 ```
