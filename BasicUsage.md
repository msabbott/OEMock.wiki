Basic Usage
=========

* First, ensure that you have read and followed the [Installation instructions](wiki/Install) and that you have included the OEMock directory on your PROPATH.
* In each test class where you want to use OEMock, include the OEMock package:
```
USING OEMock.*.
```
* Use the `OEMock` static object inside your test class to create a [Mock](wiki/Mock) or [Stub](wiki/Stub) object.
 * Further information on each of these classes is shown below
* Once the test double object(s) has been created and configured, call the `Generate()` method once on each test double.
 * A temporary directory structure, with temporary files, will be created at this point, and placed at the front of the session's PROPATH.
* After your test is complete, either successfully or unsuccessfully, delete any test doubles created.
 * `IF VALID-OBJECT(myMockObject) THEN DELETE myMockObject.`
* At the end of all tests in the class, call the static method `OEMock.CleanUp().`
 * This will delete any remaining temporary files, the temporary directory structure, and remove any changes made to the PROPATH value.
 
Stub Test Doubles
-------------
Stub test doubles can be created using the static class methods `OEMock:StubProcedure().` and `OEMock:StubClass().`
* Each method accepts one character input, giving the file name to be Stubbed.
 * *N.B.* Ensure that the file name is a relative path file name from the PROPATH.
  * For example: `OEMock:StubClass('Billing/TaxCalculator.cls).` not `OEMock:StubClass('c:/myapp/Billing/TaxCalculator.cls').` (assuming 'c:/myapp/' is on the PROPATH.)
* Each method will return an object of type `OEMock.Stub`.
* Output parameter values for a method, procedure or function can be specified using the methods:
 * SetProcedureOutputParameterValue
 * SetFunctionOutputParameterValue
 * SetMethodOutputParameterValue
 * SetFunctionReturnValue
 * SetMethodReturnValue
* Details of these methods can be found in the [class reference](wiki/Stub) for the [Stub](wiki/Stub) class.
 
Mock Test Doubles
-------------