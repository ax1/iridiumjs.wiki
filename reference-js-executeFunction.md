# executeFunction()

Given a function name, execute the function in a secure manner (instead of using the dangerous eval()).

### executeFunction(functionName, params, scope)

* functionName the function name to be executed
* params [OPTIONAL] array of params to be used as input params
* scope [OPTIONAL] The object to search for the function definition.if scope is not set, the gglobal scope is used (window)
*returns void


### Examples:

```javascript
function greetings(name){ if (name==="Irina") alert ("hello"); else alert ("bye bye");}
executeFunction(greetings); //say bye bye
executeFunction(greetings,"Olga");//say bye bye
executeFunction(greetings,"Irina");//say hello
```