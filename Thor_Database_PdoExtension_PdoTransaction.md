# PdoTransaction `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoTransaction`

A PdoRequester with transactions. The queries are only executed at this object destruction or when
commit() is explicitly called.

If $autoTransaction is set to false, it will not perform the queries at destruction but only with commit().

The DBMS MUST be compatible with transactions.

## Public methods

### function __construct()


#### Parameters

* Thor\Database\PdoExtension\PdoHandler $handler
* bool $autoTransaction = true

#### Return type

### function __destruct()


#### Return type

### function begin()
Sends a beginTransaction() to PDO.

#### Return type

void### function commit()
Sends a commit() to PDO.

#### Return type

void### function rollback()
Sends a rollBack() to PDO.

#### Return type

void### function execute()
Executes a parameterized SQL-query with the PdoHandler.

#### Parameters

* string $sql
* array $parameters = []

#### Return type

bool### function executeMultiple()
Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).

#### Parameters

* string $sql
* array $parameters
* bool $continueIfError = false

#### Return type

bool### function request()
Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.

#### Parameters

* string $sql
* array $parameters = []

#### Return type

PDOStatement### function getPdoHandler()
Gets the PdoHandler of this requester.

#### Return type

Thor\Database\PdoExtension\PdoHandler
