# PdoRequester `class`

**Namesepace** : `Thor\Database\PdoExtension\PdoRequester`

Defines a class which performs SQL queries on a PDO connection wrapped in a PdoHandler.

## Public methods

* [__construct](#__construct)() : 

* [execute](#execute)() : Executes a parameterized SQL-query with the PdoHandler.

* [executeMultiple](#executeMultiple)() : Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).

* [request](#request)() : Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.

* [getPdoHandler](#getPdoHandler)() : Gets the PdoHandler of this requester.


## Public methods

### `__construct()`


#### Parameters

* `Thor\Database\PdoExtension\PdoHandler $handler`

#### Return type : ``

### `execute()`
Executes a parameterized SQL-query with the PdoHandler.

#### Parameters

* `string $sql`
* `array $parameters = []`

#### Return type : `bool`

### `executeMultiple()`
Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).

#### Parameters

* `string $sql`
* `array $parameters`
* `bool $continueIfError = false`

#### Return type : `bool`

### `request()`
Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.

#### Parameters

* `string $sql`
* `array $parameters = []`

#### Return type : `PDOStatement`

### `getPdoHandler()`
Gets the PdoHandler of this requester.

#### Return type : `Thor\Database\PdoExtension\PdoHandler`


