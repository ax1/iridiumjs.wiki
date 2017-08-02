# run()

Given a function name, execute the function in a safe manner (instead of using the dangerous eval()).

### run(functionName, params, scope)

* functionName the function name to be executed
* params [OPTIONAL] array of params to be used as input params
* scope [OPTIONAL] The object to search for the function definition.if scope is not set, the global scope is used (window)
* return: void


### Examples:

```javascript
function greetings(name){ if (name==="Irina") alert ("hello"); else alert ("bye bye");}
ir.run(greetings); //say bye bye
ir.run(greetings,"Olga");//say bye bye
ir.run(greetings,"Irina");//say hello
```
