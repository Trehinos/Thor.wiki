# File `class`

**Namespace** : `Thor\FileSystem\File`

## Static methods

* [readFromDisk](#readFromDisk)()

## Public methods

* [__construct](#__construct)()
* [readFromDisk](#readFromDisk)()
* [isSynced](#isSynced)()
* [writeToDisk](#writeToDisk)()
* [size](#size)()
* [append](#append)()
* [read](#read)()
* [readAll](#readAll)()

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

### `readFromDisk()`
#### Parameters

* `string $path`

#### Return type : `static`

### `isSynced()`
#### Return type : `bool`

### `writeToDisk()`
### `size()`
#### Return type : `int`

### `append()`
#### Parameters

* `string $data`

### `read()`
#### Parameters

* `int $length = 1`

#### Return type : `string`

### `readAll()`
#### Return type : `string`


