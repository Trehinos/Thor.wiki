# PdoRequester `class`

**Namespace** : `Thor\Database\PdoExtension\PdoRequester`

Defines a class which performs SQL queries on a PD
## Public methods

* [__construct](#__construct)()
* [execute](#execute)() : Executes a parameterized SQL-query with the PdoHan
* [executeMultiple](#executeMultiple)() : Executes a parameterized SQL-query with the PdoHan
* [request](#request)() : Executes a parameterized SQL-query with the PdoHan
* [getPdoHandler](#getPdoHandler)() : Gets the PdoHandler of this requester.

## Public methods

### `__construct()`
#### Parameters

* `Thor\Database\PdoExtension\PdoHandler $handler`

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


