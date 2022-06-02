# CrudInterface `interface`

> **FQN** : `Thor\Database\PdoTable\CrudInterface`  

  Class CrudHelper : SQL CRUD operation requester for PdoRows.

## Summary

### Public methods

* [listAll](#listAll)() :  List all rows of the entity managed by this Crud...
* [createOne](#createOne)() :  Create one row in DB...
* [createMultiple](#createMultiple)() :  Creates multiple rows in DB...
* [table](#table)() :  Gets the table name...
* [read](#read)() :  Gets one/some/all column(s) of one row...
* [readOne](#readOne)() :  Gets one row from its primary keys...
* [readOneBy](#readOneBy)() :  Gets one row from the specified criteria...
* [readMultipleBy](#readMultipleBy)() :  Gets multiple rows from the specified criteria...
* [updateOne](#updateOne)() :  Updates all column of the corresponding row in DB...
* [deleteOne](#deleteOne)() :  Delete the corresponding row in DB...

## Details

### Public methods

#### `listAll()`
  List all rows of the entity managed by this Crud.

##### Return type : `array`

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

#### `table()`
  Gets the table name.

##### Return type : `string`

<hr>

#### `read()`
  Gets one/some/all column(s) of one row.  
 Returns `null` if the row has not been found.

##### Parameters

* [Criteria](Thor_Database_PdoTable_Criteria) `$criteria`
* `array`|`string`|`null` `$columns = null`

##### Return type : `?array`

<hr>

#### `readOne()`
  Gets one row from its primary keys.  
 Returns `null` if the row has not been found.

##### Parameters

* `array` `$primaries`

##### Return type : `?object`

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


