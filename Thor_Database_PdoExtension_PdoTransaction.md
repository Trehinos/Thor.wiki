# PdoTransaction `final class`

**Namespace** : `Thor\Database\PdoExtension\PdoTransaction`

A PdoRequester with transactions...
## Public methods

* [__construct](#__construct)()
* [__destruct](#__destruct)()
* [begin](#begin)() : Sends a beginTransaction() to PDO...
* [commit](#commit)() : Sends a commit() to PDO...
* [rollback](#rollback)() : Sends a rollBack() to PDO...
* [execute](#execute)() : Executes a parameterized SQL-query with the PdoHandler...
* [executeMultiple](#executeMultiple)() : Executes a parameterized SQL-query with the PdoHandler multiple times (one ...
* [request](#request)() : Executes a parameterized SQL-query with the PdoHandler and returns the resu...
* [getPdoHandler](#getPdoHandler)() : Gets the PdoHandler of this requester...

## Public methods

### `__construct()`
#### Parameters

* `Thor\Database\PdoExtension\PdoHandler $handler`
* `bool $autoTransaction = true`

<hr>

### `__destruct()`
<hr>

### `begin()`
Sends a beginTransaction() to PDO.

<hr>

### `commit()`
Sends a commit() to PDO.

<hr>

### `rollback()`
Sends a rollBack() to PDO.

<hr>

### `execute()`
Executes a parameterized SQL-query with the PdoHandler.

#### Parameters

* `string $sql`
* `array $parameters = []`

#### Return type : `bool`

<hr>

### `executeMultiple()`
Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).

#### Parameters

* `string $sql`
* `array $parameters`
* `bool $continueIfError = false`

#### Return type : `bool`

<hr>

### `request()`
Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.

#### Parameters

* `string $sql`
* `array $parameters = []`

#### Return type : `PDOStatement`

<hr>

### `getPdoHandler()`
Gets the PdoHandler of this requester.

#### Return type : `Thor\Database\PdoExtension\PdoHandler`

<hr>


