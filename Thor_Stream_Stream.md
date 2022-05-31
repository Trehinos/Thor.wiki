# Stream `class`

**Namespace** : `Thor\Stream\Stream`

Provides an object-oriented style for stream operations...
## Static methods

* [copyToString](#copyToString)() : Copy the content of the Stream into the returned string...
* [copyToStream](#copyToStream)() : Copy a Stream into another Stream...
* [createFromResource](#createFromResource)() : Creates a new Stream object from resource...
* [create](#create)() : Creates a new readable Stream on `php://temp` with specified data...
* [createFromFile](#createFromFile)() : Opens a file and returns the corresponding Stream...
* [openFile](#openFile)() : Open a file and returns the resource stream...

## Public methods

* [__construct](#__construct)()
* [copyToString](#copyToString)() : Copy the content of the Stream into the returned string...
* [eof](#eof)()
* [read](#read)()
* [isReadable](#isReadable)()
* [getMetadata](#getMetadata)()
* [copyToStream](#copyToStream)() : Copy a Stream into another Stream...
* [write](#write)()
* [isWritable](#isWritable)()
* [createFromResource](#createFromResource)() : Creates a new Stream object from resource...
* [create](#create)() : Creates a new readable Stream on `php://temp` with specified data...
* [createFromFile](#createFromFile)() : Opens a file and returns the corresponding Stream...
* [openFile](#openFile)() : Open a file and returns the resource stream...
* [rewind](#rewind)()
* [seek](#seek)()
* [isSeekable](#isSeekable)()
* [__destruct](#__destruct)()
* [close](#close)()
* [detach](#detach)()
* [__toString](#__toString)()
* [getContents](#getContents)()
* [getSize](#getSize)()
* [tell](#tell)()

## Static methods

### `copyToString()`
Copy the content of the Stream into the returned string.

#### Parameters

* `Thor\Stream\StreamInterface $stream`
* `int $maxLen = -1`

#### Return type : `string`

<hr>

### `copyToStream()`
Copy a Stream into another Stream.

#### Parameters

* `Thor\Stream\StreamInterface $source`
* `Thor\Stream\StreamInterface $dest`
* `int $maxLen = -1`
* `int $bufferSize = 8192`

<hr>

### `createFromResource()`
Creates a new Stream object from resource.

#### Parameters

* ` $resource`

#### Return type : `self`

<hr>

### `create()`
Creates a new readable Stream on `php://temp` with specified data.

#### Parameters

* `string $data`

#### Return type : `self`

<hr>

### `createFromFile()`
Opens a file and returns the corresponding Stream.

#### Parameters

* `string $filename`
* `string $mode`

#### Return type : `self`

<hr>

### `openFile()`
Open a file and returns the resource stream.

This is a utility function.

#### Parameters

* `string $filename`
* `string $mode`

<hr>


## Public methods

### `__construct()`
#### Parameters

* ` $stream`
* `array $options = []`

<hr>

### `copyToString()`
Copy the content of the Stream into the returned string.

#### Parameters

* `Thor\Stream\StreamInterface $stream`
* `int $maxLen = -1`

#### Return type : `string`

<hr>

### `eof()`
#### Return type : `bool`

<hr>

### `read()`
#### Parameters

* `int $length`

#### Return type : `string`

<hr>

### `isReadable()`
#### Return type : `bool`

<hr>

### `getMetadata()`
#### Parameters

* `?string $key = null`

#### Return type : `mixed`

<hr>

### `copyToStream()`
Copy a Stream into another Stream.

#### Parameters

* `Thor\Stream\StreamInterface $source`
* `Thor\Stream\StreamInterface $dest`
* `int $maxLen = -1`
* `int $bufferSize = 8192`

<hr>

### `write()`
#### Parameters

* `string $string`

#### Return type : `int`

<hr>

### `isWritable()`
#### Return type : `bool`

<hr>

### `createFromResource()`
Creates a new Stream object from resource.

#### Parameters

* ` $resource`

#### Return type : `self`

<hr>

### `create()`
Creates a new readable Stream on `php://temp` with specified data.

#### Parameters

* `string $data`

#### Return type : `self`

<hr>

### `createFromFile()`
Opens a file and returns the corresponding Stream.

#### Parameters

* `string $filename`
* `string $mode`

#### Return type : `self`

<hr>

### `openFile()`
Open a file and returns the resource stream.

This is a utility function.

#### Parameters

* `string $filename`
* `string $mode`

<hr>

### `rewind()`
<hr>

### `seek()`
#### Parameters

* `int $offset`
* `int $whence = 0`

<hr>

### `isSeekable()`
#### Return type : `bool`

<hr>

### `__destruct()`
<hr>

### `close()`
<hr>

### `detach()`
<hr>

### `__toString()`
#### Return type : `string`

<hr>

### `getContents()`
#### Return type : `string`

<hr>

### `getSize()`
#### Return type : `?int`

<hr>

### `tell()`
#### Return type : `int`

<hr>


