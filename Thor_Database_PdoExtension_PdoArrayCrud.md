# PdoArrayCrud `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoArrayCrud`

For class CrudHelper : SQL CRUD operation requester for PdoRows.

## Static methods

### function compileRowValues : array


#### Parameters

* array $row


## Public methods

### function __construct : 


#### Parameters

* string $tableName
* array $primary
* Thor\Database\PdoExtension\PdoRequester $requester

### function listAll : array


### function table : string


### function createOne : string


#### Parameters

* array $row

### function createMultiple : bool


#### Parameters

* array $rows

### function readOne : ?array


#### Parameters

* array $primaries

### function read : ?array


#### Parameters

* Thor\Database\PdoTable\Criteria $criteria
* array|string|null $columns = null

### function readOneBy : ?array


#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

### function readOneFromPid : ?array


#### Parameters

* string $pid

### function readMultipleBy : array


#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

### function updateOne : bool


#### Parameters

* array $row

### function deleteOne : bool


#### Parameters

* array $row


