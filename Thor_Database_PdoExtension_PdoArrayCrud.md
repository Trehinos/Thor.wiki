# PdoArrayCrud `final class`

**Namespace** : `Thor\Database\PdoExtension\PdoArrayCrud`

For class CrudHelper : SQL CRUD operation requester for PdoRows...
## Static methods

* [compileRowValues](#compileRowValues)()

## Public methods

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

## Static methods

### `compileRowValues()`
#### Parameters

* `array $row`

#### Return type : `array`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `string $tableName`
* `array $primary`
* `Thor\Database\PdoExtension\PdoRequester $requester`

<hr>

### `listAll()`
#### Return type : `array`

<hr>

### `table()`
#### Return type : `string`

<hr>

### `createOne()`
#### Parameters

* `array $row`

#### Return type : `string`

<hr>

### `createMultiple()`
#### Parameters

* `array $rows`

#### Return type : `bool`

<hr>

### `readOne()`
#### Parameters

* `array $primaries`

#### Return type : `?array`

<hr>

### `read()`
#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`
* `array|string|null $columns = null`

#### Return type : `?array`

<hr>

### `readOneBy()`
#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`

#### Return type : `?array`

<hr>

### `readOneFromPid()`
#### Parameters

* `string $pid`

#### Return type : `?array`

<hr>

### `readMultipleBy()`
#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`

#### Return type : `array`

<hr>

### `updateOne()`
#### Parameters

* `array $row`

#### Return type : `bool`

<hr>

### `deleteOne()`
#### Parameters

* `array $row`

#### Return type : `bool`

<hr>


