# PdoArrayCrud `final class`

> **FQN** : `Thor\Database\PdoExtension\PdoArrayCrud`  

  For class CrudHelper : SQL CRUD operation requester for PdoRows.

## Summary

### Public methods

* [__construct](#__construct)()
* [listAll](#listAll)()
* [table](#table)()
* [createOne](#createOne)()
* [createMultiple](#createMultiple)()
* [readOne](#readOne)()
* [read](#read)()
* [readOneBy](#readOneBy)()
* [readOneFromPid](#readOneFromPid)()
* [readMultipleBy](#readMultipleBy)()
* [updateOne](#updateOne)()
* [deleteOne](#deleteOne)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$tableName`
* `array` `$primary`
* [PdoRequester](Thor_Database_PdoExtension_PdoRequester) `$requester`

<hr>

#### `listAll()`
##### Return type : `array`

<hr>

#### `table()`
##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>

#### `createOne()`
##### Parameters

* `array` `$row`

##### Return type : `string`

<hr>

#### `createMultiple()`
##### Parameters

* `array` `$rows`

##### Return type : `bool`

<hr>

#### `readOne()`
##### Parameters

* `array` `$primaries`

##### Return type : `?array`

<hr>

#### `read()`
##### Parameters

* [Criteria](Thor_Database_PdoTable_Criteria) `$criteria`
* `array`|`string`|`null` `$columns = null`

##### Return type : `?array`

<hr>

#### `readOneBy()`
##### Parameters

* [Criteria](Thor_Database_PdoTable_Criteria) `$criteria`

##### Return type : `?array`

<hr>

#### `readOneFromPid()`
##### Parameters

* `string` `$pid`

##### Return type : `?array`

<hr>

#### `readMultipleBy()`
##### Parameters

* [Criteria](Thor_Database_PdoTable_Criteria) `$criteria`

##### Return type : `array`

<hr>

#### `updateOne()`
##### Parameters

* `array` `$row`

##### Return type : `bool`

<hr>

#### `deleteOne()`
##### Parameters

* `array` `$row`

##### Return type : `bool`

<hr>


