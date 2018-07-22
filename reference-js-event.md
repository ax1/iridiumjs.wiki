# ir.event()

## Manage DOM and custom events with autocleaning

Generic publish-subscribe pattern for HTML Elements. It can be also used for non HTML elements (generic event manager). 

> This is, by far, easier to use than custom events, RX or Observable technologies. You can program with async/await-promises as usual, and then, when event driven is required, use `ir.event()`.

The aim of this feature is to keep different pages to work without knowing each other implementation. In normal situations the first page must have a link to the second page (an import or using an API). By using `ir.event` model, the first page just fire events with data, and the second page will retrieve them.

This model **is compatible with the standard HTML events** architecture. This is, normal events triggered to the document will also be handled here.

Useful for top-down events (not possible in normal DOM events), but also as replacement of bottom-up DOM events (bubbling)
The custom event is attached to document, but it can flow until the target elements.

The standard DOM event model can add a listener to an element, but if it the event is sent to a parent element (document), the event is not triggered down (it is not related to useCapture feature at all).
This object registers a generic listener so when event is fired, the listener guess the function to be executed.

For DOM events, A CSS selector to target element is recommended because (the element is not really needed for the listener, but for the cleaning system):

- when element is removed, the function **listeners will be clean automatically** (so create event and forget strategy instead of keeping references to functions).
- CSS string instead of DOM element were used as parameter,because if element were removed from DOM, the element reference here would keep the element (and related events) alive and not garbage collected.


## API

```javascript
/**
 * Get the event object
 * @param  {string} name  The topic to send receive data    
 * @return {customEvent}  Object to pub/sub operations
 */
event(name) 
```

```javascript
/**
 * Fire content and forget
 * @param  {any}  data Any type with the data to be sent (Object, String, etc...)
 * @param  {string} [id] OPTIONAL. The ID of the publisher. Optional value since the ID of the sender can either be useless for the subscribers, or it can be contained into the data (ie: a JSON object from database)
 * @return {void}
 */
publish(data, id)
```

```javascript
/**
 * Subscribe to an event. When subscription is supposed to be permanent (i.e: created during window load and always active), the param ID can be discarded. For subscriptions that must be alive or destroyed during the lifetime of the window, the ID must be provided to perform autocleaning.
 * @param  {Function} fn  The handler AKA callback function. See CustomEvent detail object. Example fn=function(event){console.log(event.detail)}
 * @param  {string}   [id] OPTIONAL. The id of the subscriber. If id is a CSS selector, the subscriptions are cleared automatically when element is not in the DOM
 * @return {void}
 */
subscribe(fn, id)
```
```javascript
/**
 * Remove manually the subscription (not mandatory for id : CSS selector, since the cleaning system will unsubscribe when element is not in DOM)
 * @param  {string} id The ID of the subscription to be deleted. If id==null, the anonymous subscriptions are preserved (because anonymous subscriptions are intended to be permanent)
 * @return {void}
 */
unsubscribe(id)
```

Examples:

```javascript
// Fire event. Publish data (the ID of the sender is optional).
ir.event('resource-changed').publish({ resource:"33AA8", value:27.5 })

// Equivalent code in standard js event
document.dispatchEvent(new CustomEvent('resource-changed', { detail:{ resource:"33AA8", value:27.5 } })
```

```javascript
// Subscription to a topic
ir.event('resource-changed').subscribe(event => console.log(event.detail), '#a')

// Equivalent code in standard js event subscription
document.querySelector('#a').addEventListener('resource-changed', event => console.log(event.detail) )
```

```javascript
// Remove existing subscription (optional:if needed, since the subscr is removed when element deleted)
ir.event('resource-changed').unsubscribe('#a')

// Equivalent code in standard js event unsubscription (mandatory: the susbcr must be deleted by developer)
const fn = function(){...} //the reference was set previously when created the subscription
document.querySelector('#a')
 .removeEventListener('resource-changed', fn)
```
