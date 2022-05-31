# CrudHelper `final class`

**Namesepace** : `Thor\Database\PdoTable\CrudHelper`

Class CrudHelper : SQL CRUD operation requester for PdoRows.

## Static methods

* [instantiateFromRow](#instantiateFromRow)() : 


## Public methods

* [__construct](#__construct)() : CrudHelper constructor.
Creates a new CRUD requester to manage PdoRows

* [listAll](#listAll)() : List all rows of the entity managed by this Crud.

* [table](#table)() : 

* [createOne](#createOne)() : Create one row in DB.

* [createMultiple](#createMultiple)() : Creates multiple rows in DB.

* [readOne](#readOne)() : Gets one row from its primary keys.  
  Returns `null` if the row has not been found.

* [read](#read)() : Gets one/some/all column(s) of one row.  
  Returns `null` if the row has not been found.

* [readOneBy](#readOneBy)() : Gets one row from the specified criteria.  
  Returns `null` if the row has not been found.

* [readMultipleBy](#readMultipleBy)() : Gets multiple rows from the specified criteria.

* [updateOne](#updateOne)() : Updates all column of the corresponding row in DB.  
  Returns true if the statement has correctly been executed.

* [deleteOne](#deleteOne)() : Delete the corresponding row in DB.  
  Returns true if the statement has correctly been executed.

* [instantiateFromRow](#instantiateFromRow)() : 


## Static methods

### `instantiateFromRow()`


#### Parameters

* `string $className`
* `array $row`
* `bool $fromDb = false`
* `mixed $constructorArguments = ""`

#### Return type : `object`


## Public methods

### `__construct()`
CrudHelper constructor.
Creates a new CRUD requester to manage PdoRows

#### Parameters

* `string $className`
* `Thor\Database\PdoExtension\PdoRequester $requester`

#### Return type : ``

### `listAll()`
List all rows of the entity managed by this Crud.

#### Return type : `array`

### `table()`


#### Return type : `string`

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

### `readOne()`
Gets one row from its primary keys.  
  Returns `null` if the row has not been found.

#### Parameters

* `array $primaries`

#### Return type : `?object`

### `read()`
Gets one/some/all column(s) of one row.  
  Returns `null` if the row has not been found.

#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`
* `array|string|null $columns = null`

#### Return type : `?array`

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

### `instantiateFromRow()`


#### Parameters

* `string $className`
* `array $row`
* `bool $fromDb = false`
* `mixed $constructorArguments = ""`

#### Return type : `object`


