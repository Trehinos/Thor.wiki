# PdoArrayCrud `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoArrayCrud`

For class CrudHelper : SQL CRUD operation requester for PdoRows.

## Static methods

### function compileRowValues()


#### Parameters

* array $row

#### Return type

array
## Public methods

### function __construct()


#### Parameters

* string $tableName
* array $primary
* Thor\Database\PdoExtension\PdoRequester $requester

#### Return type

### function listAll()


#### Return type

array### function table()


#### Return type

string### function createOne()


#### Parameters

* array $row

#### Return type

string### function createMultiple()


#### Parameters

* array $rows

#### Return type

bool### function readOne()


#### Parameters

* array $primaries

#### Return type

?array### function read()


#### Parameters

* Thor\Database\PdoTable\Criteria $criteria
* array|string|null $columns = null

#### Return type

?array### function readOneBy()


#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

#### Return type

?array### function readOneFromPid()


#### Parameters

* string $pid

#### Return type

?array### function readMultipleBy()


#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

#### Return type

array### function updateOne()


#### Parameters

* array $row

#### Return type

bool### function deleteOne()


#### Parameters

* array $row

#### Return type

bool
