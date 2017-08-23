OEMock Class
============

The OEMock class provides several static methods for creating and initialising test doubles.

Class Properties
------------
* DebugMode - `LOGICAL` `STATIC`
  * The DebugMode property is used during development of OEMock, and it should not be set in a production environment.
* OutputDir - `CHARACTER` `STATIC`
  * This property can be used to set a fixed location for the temporary directory used when generating test doubles. In most cases, it should not be necessary to set a value to this property.
  * If this property is not set, OEMock will used a temporary directory location in the working directory.
 
Class Methods
----------
* `STATIC` `VOID` CleanUp()
  * This method cleans up any code generated, and any temporary directories created, for test doubles and removes any entries added to the `PROPATH`
  * This method *must* be called to reverse any changes set to the AVM environment.
  * The property OutputDir is reset in this method. Any subsequent test doubles will be created in a new temporary location, unless OutputDir is set to a value.
* `STATIC` `OEMock.Stub` StubClass(INPUT fname AS CHARACTER)
  * Creates an Stub test double for the class file name given in parameter `fname`.
    * Ensure that the path given in `fname` is a path relative to the `PROPATH` and not an absolute path.
  * Returns an object of type [OEMock.Stub](Stub)
* `STATIC` `OEMock.Stub` StubProcedure(INPUT fname AS CHARACTER)
  * Creates an Stub test double for the procedure file name given in parameter `fname`.
    * Ensure that the path given in `fname` is a path relative to the `PROPATH` and not an absolute path.
  * Returns an object of type [OEMock.Stub](Stub)
* `STATIC` `OEMock.Mock` MockClass(INPUT fname AS CHARACTER)
  * Creates an Mock test double for the class file name given in parameter `fname`.
    * Ensure that the path given in `fname` is a path relative to the `PROPATH` and not an absolute path.
  * Returns an object of type [OEMock.Mock](Mock)
* `STATIC` `OEMock.Mock` MockProcedure(INPUT fname AS CHARACTER)
  * Creates an Mock test double for the procedure file name given in parameter `fname`.
    * Ensure that the path given in `fname` is a path relative to the `PROPATH` and not an absolute path.
  * Returns an object of type [OEMock.Mock](Mock)