# CrudHelper `final class`

> **FQN** : `Thor\Database\PdoTable\CrudHelper`  
> **Implements** : [CrudInterface](Thor_Database_PdoTable_CrudInterface)  

  Class CrudHelper : SQL CRUD operation requester for PdoRows.

## Summary

### Static methods

* [instantiateFromRow](#instantiateFromRow)()

### Public methods

* [__construct](#__construct)() :  CrudHelper constructor...
* [listAll](#listAll)() :  List all rows of the entity managed by this Crud...
* [table](#table)() :  Gets the table name...
* [createOne](#createOne)() :  Create one row in DB...
* [createMultiple](#createMultiple)() :  Creates multiple rows in DB...
* [readOne](#readOne)() :  Gets one row from its primary keys...
* [read](#read)() :  Gets one/some/all column(s) of one row...
* [readOneBy](#readOneBy)() :  Gets one row from the specified criteria...
* [readMultipleBy](#readMultipleBy)() :  Gets multiple rows from the specified criteria...
* [updateOne](#updateOne)() :  Updates all column of the corresponding row in DB...
* [deleteOne](#deleteOne)() :  Delete the corresponding row in DB...

## Details

### Static methods

#### `instantiateFromRow()`
##### Parameters

* `string` `$className`
* `array` `$row`
* `bool` `$fromDb = false`
* `mixed` `$constructorArguments = ""`

##### Return type : `object`

<hr>


### Public methods

#### `__construct()`
  CrudHelper constructor.  Creates a new CRUD requester to manage PdoRows

##### Parameters

* `string` `$className`
* [PdoRequester](Thor_Database_PdoExtension_PdoRequester) `$requester`

<hr>

#### `listAll()`
  List all rows of the entity managed by this Crud.

##### Return type : `array`

<hr>

#### `table()`
  Gets the table name.

##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>

#### `createOne()`
  Create one row in DB.

##### Parameters

* `object` `$row`

##### Return type : `string`

<hr>

#### `createMultiple()`
  Creates multiple rows in DB.

##### Parameters

* `array` `$rows`

##### Return type : `bool`

<hr>

#### `readOne()`
  Gets one row from its primary keys.  
 Returns `null` if the row has not been found.

##### Parameters

* `array` `$primaries`

##### Return type : `?object`

<hr>

#### `read()`
  Gets one/some/all column(s) of one row.  
 Returns `null` if the row has not been found.

##### Parameters

* [Criteria](Thor_Database_PdoTable_Criteria) `$criteria`
* `array`|`string`|`null` `$columns = null`

##### Return type : `?array`

<hr>

#### `readOneBy()`
  Gets one row from the specified criteria.  
 Returns `null` if the row has not been found.

##### Parameters

* [Criteria](Thor_Database_PdoTable_Criteria) `$criteria`

##### Return type : `?object`

<hr>

#### `readMultipleBy()`
  Gets multiple rows from the specified criteria.

##### Parameters

* [Criteria](Thor_Database_PdoTable_Criteria) `$criteria`

##### Return type : `array`

<hr>

#### `updateOne()`
  Updates all column of the corresponding row in DB.  
 Returns true if the statement has correctly been executed.

##### Parameters

* `object` `$row`

##### Return type : `bool`

<hr>

#### `deleteOne()`
  Delete the corresponding row in DB.  
 Returns true if the statement has correctly been executed.

##### Parameters

* `object` `$row`

##### Return type : `bool`

<hr>


