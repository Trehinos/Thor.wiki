# PdoTransaction `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoTransaction`

A PdoRequester with transactions. The queries are only executed at this object destruction or when
commit() is explicitly called.  
  If $autoTransaction is set to false, it will not perform the queries at destruction but only with commit().  
  The DBMS MUST be compatible with transactions.

## Public methods

* [__construct](#__construct)() : 

* [__destruct](#__destruct)() : 

* [begin](#begin)() : Sends a beginTransaction() to PDO.

* [commit](#commit)() : Sends a commit() to PDO.

* [rollback](#rollback)() : Sends a rollBack() to PDO.

* [execute](#execute)() : Executes a parameterized SQL-query with the PdoHandler.

* [executeMultiple](#executeMultiple)() : Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).

* [request](#request)() : Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.

* [getPdoHandler](#getPdoHandler)() : Gets the PdoHandler of this requester.


## Public methods

### `__construct()`


#### Parameters

* `Thor\Database\PdoExtension\PdoHandler $handler`
* `bool $autoTransaction = true`

#### Return type : ``

### `__destruct()`


#### Return type : ``

### `begin()`
Sends a beginTransaction() to PDO.

#### Return type : `void`

### `commit()`
Sends a commit() to PDO.

#### Return type : `void`

### `rollback()`
Sends a rollBack() to PDO.

#### Return type : `void`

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


