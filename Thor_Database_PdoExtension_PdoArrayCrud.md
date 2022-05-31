# PdoArrayCrud `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoArrayCrud`

For class CrudHelper : SQL CRUD operation requester for PdoRows.

## Static methods

* [compileRowValues](#compileRowValues)() : 


## Public methods

* [__construct](#__construct)() : 

* [listAll](#listAll)() : 

* [table](#table)() : 

* [createOne](#createOne)() : 

* [createMultiple](#createMultiple)() : 

* [readOne](#readOne)() : 

* [read](#read)() : 

* [readOneBy](#readOneBy)() : 

* [readOneFromPid](#readOneFromPid)() : 

* [readMultipleBy](#readMultipleBy)() : 

* [updateOne](#updateOne)() : 

* [deleteOne](#deleteOne)() : 


## Static methods

### `compileRowValues()`


#### Parameters

* `array $row`

#### Return type : `array`


## Public methods

### `__construct()`


#### Parameters

* `string $tableName`
* `array $primary`
* `Thor\Database\PdoExtension\PdoRequester $requester`

#### Return type : ``

### `listAll()`


#### Return type : `array`

### `table()`


#### Return type : `string`

### `createOne()`


#### Parameters

* `array $row`

#### Return type : `string`

### `createMultiple()`


#### Parameters

* `array $rows`

#### Return type : `bool`

### `readOne()`


#### Parameters

* `array $primaries`

#### Return type : `?array`

### `read()`


#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`
* `array|string|null $columns = null`

#### Return type : `?array`

### `readOneBy()`


#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`

#### Return type : `?array`

### `readOneFromPid()`


#### Parameters

* `string $pid`

#### Return type : `?array`

### `readMultipleBy()`


#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`

#### Return type : `array`

### `updateOne()`


#### Parameters

* `array $row`

#### Return type : `bool`

### `deleteOne()`


#### Parameters

* `array $row`

#### Return type : `bool`


