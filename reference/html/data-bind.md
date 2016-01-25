# data-bind

> This property is **automatically created, therefore it should be never typed** when implementing a template. This information is only useful for debugging purposes.

It marks the value (in the model) to be updated when an html input, select, or any form tag, has changed its value. This property is automatically inserted into the tag when the html template is running the first time. It allows synchronize that "form tag" with any other tag requesting the value. This is also called **two-way data binding*.

### Example:

When developing your application, create an input with the property userName, taken from the model.


```
#!html


<div data-model="user-details">
    <input name="fullname" value="{{userName}}"></input>
    <p>you are {{userName}}</p>
</div>
```


When the application is running, the input tag is synchronized with the model, so if the model changes, the input tag would be updated, AND if the user types inside the input, the model,and all the tags containing that key (userName) would be updated. The processed html will contain the data-bind property.



```
#!html


<div data-model="user-details">
    <input name="fullname" value="mark nakamoto" data-bind="userName"></input>
    <p>you are <span data-value="{{userName}}">mark nakamoto</span></p>
</div>
```
