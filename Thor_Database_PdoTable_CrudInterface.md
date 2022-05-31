# CrudInterface `interface`

**Namesepace** : `Thor\Database\PdoTable\CrudInterface`

Class CrudHelper : SQL CRUD operation requester for PdoRows.

## Public methods

* [listAll](#listAll)() : List all rows of the entity managed by this Crud.

* [createOne](#createOne)() : Create one row in DB.

* [createMultiple](#createMultiple)() : Creates multiple rows in DB.

* [table](#table)() : Gets the table name.

* [read](#read)() : Gets one/some/all column(s) of one row.  
  Returns `null` if the row has not been found.

* [readOne](#readOne)() : Gets one row from its primary keys.  
  Returns `null` if the row has not been found.

* [readOneBy](#readOneBy)() : Gets one row from the specified criteria.  
  Returns `null` if the row has not been found.

* [readMultipleBy](#readMultipleBy)() : Gets multiple rows from the specified criteria.

* [updateOne](#updateOne)() : Updates all column of the corresponding row in DB.  
  Returns true if the statement has correctly been executed.

* [deleteOne](#deleteOne)() : Delete the corresponding row in DB.  
  Returns true if the statement has correctly been executed.


## Public methods

### `listAll()`
List all rows of the entity managed by this Crud.

#### Return type : `array`

### `createOne()`
Create one row in DB.

#### Parameters

* `object $row`

#### Return type : `string`

### `createMultiple()`
Creates multiple rows in DB.

#### Parameters

* `array $rows`

#### Return type : `bool`

### `table()`
Gets the table name.

#### Return type : `string`

### `read()`
Gets one/some/all column(s) of one row.  
  Returns `null` if the row has not been found.

#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`
* `array|string|null $columns = null`

#### Return type : `?array`

### `readOne()`
Gets one row from its primary keys.  
  Returns `null` if the row has not been found.

#### Parameters

* `array $primaries`

#### Return type : `?object`

### `readOneBy()`
Gets one row from the specified criteria.  
  Returns `null` if the row has not been found.

#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`

#### Return type : `?object`

### `readMultipleBy()`
Gets multiple rows from the specified criteria.

#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`

#### Return type : `array`

### `updateOne()`
Updates all column of the corresponding row in DB.  
  Returns true if the statement has correctly been executed.

#### Parameters

* `object $row`

#### Return type : `bool`

### `deleteOne()`
Delete the corresponding row in DB.  
  Returns true if the statement has correctly been executed.

#### Parameters

* `object $row`

#### Return type : `bool`


