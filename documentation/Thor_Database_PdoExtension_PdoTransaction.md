# PdoTransaction `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoTransaction`

A PdoRequester with transactions. The queries are only executed at this object destruction or when
commit() is explicitly called.

If $autoTransaction is set to false, it will not perform the queries at destruction but only with commit().

The DBMS MUST be compatible with transactions.

## Public methods

### function __construct : 


#### Parameters

* Thor\Database\PdoExtension\PdoHandler $handler
* bool $autoTransaction = true

### function __destruct : 


### function begin : void
Sends a beginTransaction() to PDO.

### function commit : void
Sends a commit() to PDO.

### function rollback : void
Sends a rollBack() to PDO.

### function execute : bool
Executes a parameterized SQL-query with the PdoHandler.

#### Parameters

* string $sql
* array $parameters = []

### function executeMultiple : bool
Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).

#### Parameters

* string $sql
* array $parameters
* bool $continueIfError = false

### function request : PDOStatement
Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.

#### Parameters

* string $sql
* array $parameters = []

### function getPdoHandler : Thor\Database\PdoExtension\PdoHandler
Gets the PdoHandler of this requester.


