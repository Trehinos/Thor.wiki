# PdoArrayCrud `final class`

**Namespace** : `Thor\Database\PdoExtension\PdoArrayCrud`

For class CrudHelper : SQL CRUD operation requester for PdoRows.

## Static methods

* [compileRowValues](#compileRowValues)()1

## Public methods

* [__construct](#__construct)()1
* [listAll](#listAll)()1
* [table](#table)()1
* [createOne](#createOne)()1
* [createMultiple](#createMultiple)()1
* [readOne](#readOne)()1
* [read](#read)()1
* [readOneBy](#readOneBy)()1
* [readOneFromPid](#readOneFromPid)()1
* [readMultipleBy](#readMultipleBy)()1
* [updateOne](#updateOne)()1
* [deleteOne](#deleteOne)()1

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


