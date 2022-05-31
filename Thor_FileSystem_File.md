# File `class`

**Namespace** : `Thor\FileSystem\File`

## Static methods

* [readFromDisk](#readFromDisk)()1

## Public methods

* [__construct](#__construct)()1
* [readFromDisk](#readFromDisk)()1
* [isSynced](#isSynced)()1
* [writeToDisk](#writeToDisk)()1
* [size](#size)()1
* [append](#append)()1
* [read](#read)()1
* [readAll](#readAll)()1

## Static methods

### `readFromDisk()`
#### Parameters

* `string $path`

#### Return type : `static`


## Public methods

### `__construct()`
#### Parameters

* `string $filename`
* `Thor\Stream\Stream|string|null $content = null`

#### Return type : ``

### `readFromDisk()`
#### Parameters

* `string $path`

#### Return type : `static`

### `isSynced()`
#### Return type : `bool`

### `writeToDisk()`
#### Return type : `void`

### `size()`
#### Return type : `int`

### `append()`
#### Parameters

* `string $data`

#### Return type : `void`

### `read()`
#### Parameters

* `int $length = 1`

#### Return type : `string`

### `readAll()`
#### Return type : `string`


