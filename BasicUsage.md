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