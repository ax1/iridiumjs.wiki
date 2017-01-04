# data-options

Enhance the template with useful add-ons. Currently, `autorefresh` and `autosave` are implemented but more options can be available via extensions in  future releases.

### Syntax:

`<tagName data-model='...' data-options='option1 [option2] [option3...]' >`

Note that data-options is always related to a data-model attribute.

Available options:

- `autorefresh`: update automatically the content from the server every 1 second. This option is useful when not using webSockets and the content must be refreshing continuously.

- `autosave`: save automatically the data (model) in the server when a change has occurred. For instance when typing in an input field, and two-way data binding is activated, the model is changing, so the updates are sent to the server. This option is really useful to emulate native apps behaviour, instead of adding a `save` button when the content changes.

### Examples:

```html
<!--When the user changes the flag name,
 the resource flag will be updated in the server-->
<div data-model='flag' data-provider='services/flag/{{id}}'
 data-options='autosave'>
  <div>{{name}}</div>
  <div><input name='flagName' value='{{name}}'></input></div>
</div>
```

```html
<!--The web page will always have the latest list from the server,
no need to request for new flags-->
<div data-model='flags' data-provider='services/flags'
 data-options='autorefresh'>
  <p>{{0}}</p>
</div>
```

### See also

[ir.controller()](reference-js-controller)
