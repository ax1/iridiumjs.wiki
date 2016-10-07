# ir.router()

Perform custom code when requesting a page.

When a new page is requested, the address in the browser's location bar shows the page that will be downloaded (or processed). 

For instance:
- http://localhost is our starting page
- http://localhost/news a FULL new page would be retrieved,loaded and displayed.
- http://localhost/news/#/international (note the #). the international page is downloaded and loaded INTO news page. This is the normal behaviour with iridium.
- http://localhost/news/#/international  if a custom router() has been implemented, the behaviour can be anything. In fact, it is a javascript function, so it can download pages, create custom html, perform filters, etc.   
  
> Note: you may also look at html-routing at reference

## Usage

### ir.router(path)
- param path: the relative path of the router. The part of the url address after the #/ element. 
- returns: the router object for that path. 

the router object contains the following methods:
-

## Examples