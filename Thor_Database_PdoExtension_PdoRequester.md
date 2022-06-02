# PdoRequester `class`

> **FQN** : `Thor\Database\PdoExtension\PdoRequester`  

  Defines a class which performs SQL queries on a PDO connection wrapped in a PdoHandler.

## Summary

### Public methods

* [__construct](#__construct)()
* [execute](#execute)() :  Executes a parameterized SQL-query with the PdoHandler...
* [executeMultiple](#executeMultiple)() :  Executes a parameterized SQL-query with the PdoHandler multiple times (one...
* [request](#request)() :  Executes a parameterized SQL-query with the PdoHandler and returns the res...
* [getPdoHandler](#getPdoHandler)() :  Gets the PdoHandler of this requester...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [PdoHandler](Thor_Database_PdoExtension_PdoHandler) `$handler`

<hr>

#### `execute()`
  Executes a parameterized SQL-query with the PdoHandler.

##### Parameters

* `string` `$sql`
* `array` `$parameters = []`

##### Return type : `bool`

<hr>

#### `executeMultiple()`
  Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).

##### Parameters

* `string` `$sql`
* `array` `$parameters`
* `bool` `$continueIfError = false`

##### Return type : `bool`

<hr>

#### `request()`
  Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.

##### Parameters

* `string` `$sql`
* `array` `$parameters = []`

##### Return type : `PDOStatement`

<hr>

#### `getPdoHandler()`
  Gets the PdoHandler of this requester.

##### Return type : [PdoHandler](Thor_Database_PdoExtension_PdoHandler)

<hr>


