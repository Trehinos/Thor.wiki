# CrudInterface `interface`

**Namesepace** : `Thor\Database\PdoTable\CrudInterface`

Class CrudHelper : SQL CRUD operation requester for PdoRows.

## Public methods

### function listAll()
List all rows of the entity managed by this Crud.

#### Return type

array### function createOne()
Create one row in DB.

#### Parameters

* object $row

#### Return type

string### function createMultiple()
Creates multiple rows in DB.

#### Parameters

* array $rows

#### Return type

bool### function table()
Gets the table name.

#### Return type

string### function read()
Gets one/some/all column(s) of one row.

Returns `null` if the row has not been found.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria
* array|string|null $columns = null

#### Return type

?array### function readOne()
Gets one row from its primary keys.

Returns `null` if the row has not been found.

#### Parameters

* array $primaries

#### Return type

?object### function readOneBy()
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

bool
