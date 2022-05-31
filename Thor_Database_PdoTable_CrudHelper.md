# CrudHelper `final class`

**Namesepace** : `Thor\Database\PdoTable\CrudHelper`

Class CrudHelper : SQL CRUD operation requester for PdoRows.

## Static methods

### function instantiateFromRow()


#### Parameters

* string $className
* array $row
* bool $fromDb = false
* mixed $constructorArguments = ""

#### Return type

object
## Public methods

### function __construct()
CrudHelper constructor.
Creates a new CRUD requester to manage PdoRows

#### Parameters

* string $className
* Thor\Database\PdoExtension\PdoRequester $requester

#### Return type

### function listAll()
List all rows of the entity managed by this Crud.

#### Return type

array### function table()


#### Return type

string### function createOne()
Create one row in DB.

#### Parameters

* object $row

#### Return type

string### function createMultiple()
Creates multiple rows in DB.

#### Parameters

* array $rows

#### Return type

bool### function readOne()
Gets one row from its primary keys.

Returns `null` if the row has not been found.

#### Parameters

* array $primaries

#### Return type

?object### function read()
Gets one/some/all column(s) of one row.

Returns `null` if the row has not been found.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria
* array|string|null $columns = null

#### Return type

?array### function readOneBy()
Gets one row from the specified criteria.

Returns `null` if the row has not been found.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

#### Return type

?object### function readMultipleBy()
Gets multiple rows from the specified criteria.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

#### Return type

array### function updateOne()
Updates all column of the corresponding row in DB.

Returns true if the statement has correctly been executed.

#### Parameters

* object $row

#### Return type

bool### function deleteOne()
Delete the corresponding row in DB.

Returns true if the statement has correctly been executed.

#### Parameters

* object $row

#### Return type

bool### function instantiateFromRow()


#### Parameters

* string $className
* array $row
* bool $fromDb = false
* mixed $constructorArguments = ""

#### Return type

object
