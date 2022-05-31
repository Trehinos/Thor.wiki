# PdoHandler `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoHandler`

This class offer a PDO wrapper, to differ the database connection from the object instantiation.

Use PdoHandler->getPdo() to get the PDO object and connect to the database.

## Public methods

### function __construct : 
Constructs a new PdoHandler.

#### Parameters

* string $dsn
* ?string $user = null
* ?string $password = null
* int $defaultCase = 0
* array $customOptions = []

### function getDriverName : ?string


### function isConnected : bool
Returns true if PDO object has been constructed, false otherwise.

### function getPdo : PDO
Returns the current PDO object or constructs it with the PdoHandler parameters.


## Public properties

### dsn:string
### user:?string
### password:?string
### defaultCase:int
### customOptions:array

