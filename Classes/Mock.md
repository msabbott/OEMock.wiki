Mock Class
==========

The Mock class is used for creating a mock test double. A Mock object extends the basic shell functionality of a [Stub](Classes/Stub.md) double, and allows you to specify expectations regarding how many times, and with what parameter values, a method, function or procedure should be called.

Class Methods
----------

**SetFunctionOutputParameterValue**(INPUT funcName AS CHARACTER, INPUT paramName AS CHARACTER, INPUT paramReturnValue AS CHARACTER)
This method sets the value of an output parameter in a named function

Parameters:
* funcName (CHARACTER) - The name of the function to set the output parameter value for
* paramName (CHARACTER) - The name of the output parameter to set
* paramReturnValue (CHARACTER) - The desired output value for the parameter

**SetFunctionReturnValue**(INPUT funcName AS CHARACTER, INPUT retValue AS CHARACTER)
This method sets the return value of a named function to the specified value.

Parameters:
* funcName (CHARACTER) - The name of the function to set the return value for
* retValue (CHARACTER) - The desired return value for the function

**SetMethodOutputParameterValue**(INPUT methName AS CHARACTER, INPUT paramName AS CHARACTER, INPUT paramReturnValue AS CHARACTER)
This method sets the value of an output parameter in a named class method

Parameters:
* methName (CHARACTER) - The name of the class method to set the output parameter value for
* paramName (CHARACTER) - The name of the output parameter to set
* paramReturnValue (CHARACTER) - The desired output value for the parameter

**SetMethodReturnValue**(INPUT methName AS CHARACTER, INPUT retValue AS CHARACTER)
This method sets the return value of a named class method to the specified value.

Parameters:
* methName (CHARACTER) - The name of the class method to set the return value for
* retValue (CHARACTER) - The desired return value for the class method

**SetProcedureOutputParameterValue**(INPUT procName AS CHARACTER, INPUT paramName AS CHARACTER, INPUT paramReturnValue AS CHARACTER)
This method sets the value of an output parameter in a named procedure

Parameters:
* procName (CHARACTER) - The name of the procedure to set the output parameter value for
* paramName (CHARACTER) - The name of the output parameter to set
* paramReturnValue (CHARACTER) - The desired output value for the parameter
