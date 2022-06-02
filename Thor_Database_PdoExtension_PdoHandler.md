# PdoHandler `final class`

> **FQN** : `Thor\Database\PdoExtension\PdoHandler`  

  This class offer a PDO wrapper, to differ the database connection from the object instantiation.  
 Use PdoHandler->getPdo() to get the PDO object and connect to the database.

## Summary

### Public properties

* $dsn `:string`
* $user `:?string`
* $password `:?string`
* $defaultCase `:int`
* $customOptions `:array`

### Public methods

* [__construct](#__construct)() :  Constructs a new PdoHandler...
* [getDriverName](#getDriverName)()
* [isConnected](#isConnected)() :  Returns true if PDO object has been constructed, false otherwise...
* [getPdo](#getPdo)() :  Returns the current PDO object or constructs it with the PdoHandler parame...

## Details

### Public methods

#### `__construct()`
  Constructs a new PdoHandler.

##### Parameters

* `string` `$dsn`
* `?string` `$user = null`
* `?string` `$password = null`
* `int` `$defaultCase = 0`
* `array` `$customOptions = []`

<hr>

#### `getDriverName()`
##### Return type : `?string`

<hr>

#### `isConnected()`
  Returns true if PDO object has been constructed, false otherwise.

##### Return type : `bool`

<hr>

#### `getPdo()`
  Returns the current PDO object or constructs it with the PdoHandler parameters.

##### Return type : `PDO`

<hr>


