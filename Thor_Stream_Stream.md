# Stream `class`

**Namesepace** : `Thor\Stream\Stream`

Provides an object-oriented style for stream operations.

## Static methods

* [copyToString](#copyToString)() : Copy the content of the Stream into the returned string.

* [copyToStream](#copyToStream)() : Copy a Stream into another Stream.

* [createFromResource](#createFromResource)() : Creates a new Stream object from resource.

* [create](#create)() : Creates a new readable Stream on `php://temp` with specified data.

* [createFromFile](#createFromFile)() : Opens a file and returns the corresponding Stream.

* [openFile](#openFile)() : Open a file and returns the resource stream.  
  This is a utility function.


## Public methods

* [__construct](#__construct)() : 

* [copyToString](#copyToString)() : Copy the content of the Stream into the returned string.

* [eof](#eof)() : 

* [read](#read)() : 

* [isReadable](#isReadable)() : 

* [getMetadata](#getMetadata)() : 

* [copyToStream](#copyToStream)() : Copy a Stream into another Stream.

* [write](#write)() : 

* [isWritable](#isWritable)() : 

* [createFromResource](#createFromResource)() : Creates a new Stream object from resource.

* [create](#create)() : Creates a new readable Stream on `php://temp` with specified data.

* [createFromFile](#createFromFile)() : Opens a file and returns the corresponding Stream.

* [openFile](#openFile)() : Open a file and returns the resource stream.  
  This is a utility function.

* [rewind](#rewind)() : 

* [seek](#seek)() : 

* [isSeekable](#isSeekable)() : 

* [__destruct](#__destruct)() : 

* [close](#close)() : 

* [detach](#detach)() : 

* [__toString](#__toString)() : 

* [getContents](#getContents)() : 

* [getSize](#getSize)() : 

* [tell](#tell)() : 


## Static methods

### `copyToString()`
Copy the content of the Stream into the returned string.

#### Parameters

* `Thor\Stream\StreamInterface $stream`
* `int $maxLen = -1`

#### Return type : `string`

### `copyToStream()`
Copy a Stream into another Stream.

#### Parameters

* `Thor\Stream\StreamInterface $source`
* `Thor\Stream\StreamInterface $dest`
* `int $maxLen = -1`
* `int $bufferSize = 8192`

#### Return type : `void`

### `createFromResource()`
Creates a new Stream object from resource.

#### Parameters

* ` $resource`

#### Return type : `self`

### `create()`
Creates a new readable Stream on `php://temp` with specified data.

#### Parameters

* `string $data`

#### Return type : `self`

### `createFromFile()`
Opens a file and returns the corresponding Stream.

#### Parameters

* `string $filename`
* `string $mode`

#### Return type : `self`

### `openFile()`
Open a file and returns the resource stream.  
  This is a utility function.

#### Parameters

* `string $filename`
* `string $mode`

#### Return type : ``


## Public methods

### `__construct()`


#### Parameters

* ` $stream`
* `array $options = []`

#### Return type : ``

### `copyToString()`
Copy the content of the Stream into the returned string.

#### Parameters

* `Thor\Stream\StreamInterface $stream`
* `int $maxLen = -1`

#### Return type : `string`

### `eof()`


#### Return type : `bool`

### `read()`


#### Parameters

* `int $length`

#### Return type : `string`

### `isReadable()`


#### Return type : `bool`

### `getMetadata()`


#### Parameters

* `?string $key = null`

#### Return type : `mixed`

### `copyToStream()`
Copy a Stream into another Stream.

#### Parameters

* `Thor\Stream\StreamInterface $source`
* `Thor\Stream\StreamInterface $dest`
* `int $maxLen = -1`
* `int $bufferSize = 8192`

#### Return type : `void`

### `write()`


#### Parameters

* `string $string`

#### Return type : `int`

### `isWritable()`


#### Return type : `bool`

### `createFromResource()`
Creates a new Stream object from resource.

#### Parameters

* ` $resource`

#### Return type : `self`

### `create()`
Creates a new readable Stream on `php://temp` with specified data.

#### Parameters

* `string $data`

#### Return type : `self`

### `createFromFile()`
Opens a file and returns the corresponding Stream.

#### Parameters

* `string $filename`
* `string $mode`

#### Return type : `self`

### `openFile()`
Open a file and returns the resource stream.  
  This is a utility function.

#### Parameters

* `string $filename`
* `string $mode`

#### Return type : ``

### `rewind()`


#### Return type : `void`

### `seek()`


#### Parameters

* `int $offset`
* `int $whence = 0`

#### Return type : `void`

### `isSeekable()`


#### Return type : `bool`

### `__destruct()`


#### Return type : ``

### `close()`


#### Return type : `void`

### `detach()`


#### Return type : ``

### `__toString()`


#### Return type : `string`

### `getContents()`


#### Return type : `string`

### `getSize()`


#### Return type : `?int`

### `tell()`


#### Return type : `int`


