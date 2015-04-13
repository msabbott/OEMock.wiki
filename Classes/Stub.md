Stub Class
==========

The Stub class is used for creating a stub test double. This will provide the basic shell of an existing class or procedure file. Output parameter values, and return values, can be specified before the stub object is generated.

Class Methods
----------

* `VOID` SetFunctionOutputParameterValue(INPUT funcName AS CHARACTER, INPUT paramName AS CHARACTER, INPUT paramReturnValue AS CHARACTER)
 * This method sets the value of an output parameter in a named function
 * Parameter: funcName (CHARACTER) - The name of the function to set the output parameter value for
 * Parameter: paramName (CHARACTER) - The name of the output parameter to set
 * Parameter: paramReturnValue (CHARACTER) - The desired output value for the parameter
* `VOID` SetFunctionReturnValue(INPUT funcName AS CHARACTER, INPUT retValue AS CHARACTER)
 * This method sets the return value of a named function to the specified value.
 * Parameter: funcName (CHARACTER) - The name of the function to set the return value for
 * Parameter: retValue (CHARACTER) - The desired return value for the function
* `VOID` SetMethodOutputParameterValue(INPUT methName AS CHARACTER, INPUT paramName AS CHARACTER, INPUT paramReturnValue AS CHARACTER)
 * This method sets the value of an output parameter in a named class method
 * Parameter: methName (CHARACTER) - The name of the class method to set the output parameter value for
 * Parameter: paramName (CHARACTER) - The name of the output parameter to set
 * Parameter: paramReturnValue (CHARACTER) - The desired output value for the parameter
* `VOID` SetMethodReturnValue(INPUT methName AS CHARACTER, INPUT retValue AS CHARACTER)
 * This method sets the return value of a named class method to the specified value.
 * Parameter: methName (CHARACTER) - The name of the class method to set the return value for
 * Parameter: retValue (CHARACTER) - The desired return value for the class method
* `VOID` SetProcedureOutputParameterValue(INPUT procName AS CHARACTER, INPUT paramName AS CHARACTER, INPUT paramReturnValue AS CHARACTER)
 * This method sets the value of an output parameter in a named procedure
 * Parameter: procName (CHARACTER) - The name of the procedure to set the output parameter value for
 * Parameter: paramName (CHARACTER) - The name of the output parameter to set
 * Parameter: paramReturnValue (CHARACTER) - The desired output value for the parameter
