# CrudHelper `final class`

**Namesepace** : `Thor\Database\PdoTable\CrudHelper`

Class CrudHelper : SQL CRUD operation requester for PdoRows.

## Static methods

### function instantiateFromRow : object


#### Parameters

* string $className
* array $row
* bool $fromDb = false
* mixed $constructorArguments = ""


## Public methods

### function __construct : 
CrudHelper constructor.
Creates a new CRUD requester to manage PdoRows

#### Parameters

* string $className
* Thor\Database\PdoExtension\PdoRequester $requester

### function listAll : array
List all rows of the entity managed by this Crud.

### function table : string


### function createOne : string
Create one row in DB.

#### Parameters

* object $row

### function createMultiple : bool
Creates multiple rows in DB.

#### Parameters

* array $rows

### function readOne : ?object
Gets one row from its primary keys.

Returns `null` if the row has not been found.

#### Parameters

* array $primaries

### function read : ?array
Gets one/some/all column(s) of one row.

Returns `null` if the row has not been found.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria
* array|string|null $columns = null

### function readOneBy : ?object
Gets one row from the specified criteria.

Returns `null` if the row has not been found.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

### function readMultipleBy : array
Gets multiple rows from the specified criteria.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

### function updateOne : bool
Updates all column of the corresponding row in DB.

Returns true if the statement has correctly been executed.

#### Parameters

* object $row

### function deleteOne : bool
Delete the corresponding row in DB.

Returns true if the statement has correctly been executed.

#### Parameters

* object $row

### function instantiateFromRow : object


#### Parameters

* string $className
* array $row
* bool $fromDb = false
* mixed $constructorArguments = ""


