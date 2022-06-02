# Stream `class`

> **FQN** : `Thor\Stream\Stream`  
> **Implements** : [StreamInterface](Thor_Stream_StreamInterface), `Stringable`  

  Provides an object-oriented style for stream operations.

## Summary

### Static methods

* [copyToString](#copyToString)() :  Copy the content of the Stream into the returned string...
* [copyToStream](#copyToStream)() :  Copy a Stream into another Stream...
* [createFromResource](#createFromResource)() :  Creates a new Stream object from resource...
* [create](#create)() :  Creates a new readable Stream on `php://temp` with specified data...
* [createFromFile](#createFromFile)() :  Opens a file and returns the corresponding Stream...
* [openFile](#openFile)() :  Open a file and returns the resource stream...

### Public methods

* [__construct](#__construct)()
* [eof](#eof)() :  Returns true if the stream is at the end of the stream...
* [read](#read)() :  Read data from the stream...
* [isReadable](#isReadable)() :  Returns whether or not the stream is readable...
* [getMetadata](#getMetadata)() :  Get stream metadata as an associative array or retrieve a specific key...
* [write](#write)() :  Write data to the stream...
* [isWritable](#isWritable)() :  Returns whether or not the stream is writable...
* [rewind](#rewind)() :  Seek to the beginning of the stream...
* [seek](#seek)() :  Seek to a position in the stream...
* [isSeekable](#isSeekable)() :  Returns whether or not the stream is seekable...
* [__destruct](#__destruct)()
* [close](#close)() :  Closes the stream and any underlying resources...
* [detach](#detach)() :  Separates any underlying resources from the stream...
* [__toString](#__toString)() :  Reads all data from the stream into a string, from the beginning to end...
* [getContents](#getContents)() :  Returns the remaining contents in a string ...
* [getSize](#getSize)() :  Get the size of the stream if known...
* [tell](#tell)() :  Returns the current position of the file read/write pointer ...

## Details

### Static methods

#### `copyToString()`
  Copy the content of the Stream into the returned string.

##### Parameters

* [StreamInterface](Thor_Stream_StreamInterface) `$stream`
* `int` `$maxLen = -1`

##### Return type : `string`

<hr>

#### `copyToStream()`
  Copy a Stream into another Stream.

##### Parameters

* [StreamInterface](Thor_Stream_StreamInterface) `$source`
* [StreamInterface](Thor_Stream_StreamInterface) `$dest`
* `int` `$maxLen = -1`
* `int` `$bufferSize = 8192`

<hr>

#### `createFromResource()`
  Creates a new Stream object from resource.

##### Parameters

* mixed `$resource`

##### Return type : `self`

<hr>

#### `create()`
  Creates a new readable Stream on `php://temp` with specified data.

##### Parameters

* `string` `$data`

##### Return type : `self`

<hr>

#### `createFromFile()`
  Opens a file and returns the corresponding Stream.

##### Parameters

* `string` `$filename`
* `string` `$mode`

##### Return type : `self`

<hr>

#### `openFile()`
  Open a file and returns the resource stream.  
 This is a utility function.

##### Parameters

* `string` `$filename`
* `string` `$mode`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* mixed `$stream`
* `array` `$options = []`

<hr>

#### `eof()`
  Returns true if the stream is at the end of the stream.

##### Return type : `bool`

<hr>

#### `read()`
  Read data from the stream.

##### Parameters

* `int` `$length`

##### Return type : `string`

<hr>

#### `isReadable()`
  Returns whether or not the stream is readable.

##### Return type : `bool`

<hr>

#### `getMetadata()`
  Get stream metadata as an associative array or retrieve a specific key.  
 The keys returned are identical to the keys returned from PHP's  stream_get_meta_data() function.

##### Parameters

* `?string` `$key = null`

##### Return type : `mixed`

<hr>

#### `write()`
  Write data to the stream.

##### Parameters

* `string` `$string`

##### Return type : `int`

<hr>

#### `isWritable()`
  Returns whether or not the stream is writable.

##### Return type : `bool`

<hr>

#### `rewind()`
  Seek to the beginning of the stream.  
 If the stream is not seekable, this method will raise an exception;  otherwise, it will perform a seek(0).

<hr>

#### `seek()`
  Seek to a position in the stream.

##### Parameters

* `int` `$offset`
* `int` `$whence = 0`

<hr>

#### `isSeekable()`
  Returns whether or not the stream is seekable.

##### Return type : `bool`

<hr>

#### `__destruct()`
<hr>

#### `close()`
  Closes the stream and any underlying resources.

<hr>

#### `detach()`
  Separates any underlying resources from the stream.  
 After the stream has been detached, the stream is in an unusable state.

<hr>

#### `__toString()`
  Reads all data from the stream into a string, from the beginning to end.  
 This method MUST attempt to seek to the beginning of the stream before  reading data and read the stream until the end is reached.  
 Warning: This could attempt to load a large amount of data into memory.  
 This method MUST NOT raise an exception in order to conform with PHP's  string casting operations.

##### Return type : `string`

<hr>

#### `getContents()`
  Returns the remaining contents in a string

##### Return type : `string`

<hr>

#### `getSize()`
  Get the size of the stream if known.

##### Return type : `?int`

<hr>

#### `tell()`
  Returns the current position of the file read/write pointer

##### Return type : `int`

<hr>


