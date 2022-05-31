# PdoRequester `class`

**Namesepace** : `Thor\Database\PdoExtension\PdoRequester`

Defines a class which performs SQL queries on a PDO connection wrapped in a PdoHandler.

## Public methods

### function __construct()


#### Parameters

* Thor\Database\PdoExtension\PdoHandler $handler

#### Return type

### function execute()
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
