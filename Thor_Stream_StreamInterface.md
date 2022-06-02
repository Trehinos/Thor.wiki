# StreamInterface `interface`

> **FQN** : `Thor\Stream\StreamInterface`  
> **Implements** : `Stringable`  

  Describes a data stream.  
 Typically, an instance will wrap a PHP stream; this interface provides  a wrapper around the most common operations, including serialization of  the entire stream to a string.

## Summary

### Public methods

* [__toString](#__toString)() :  Reads all data from the stream into a string, from the beginning to end...
* [close](#close)() :  Closes the stream and any underlying resources...
* [detach](#detach)() :  Separates any underlying resources from the stream...
* [getSize](#getSize)() :  Get the size of the stream if known...
* [tell](#tell)() :  Returns the current position of the file read/write pointer ...
* [eof](#eof)() :  Returns true if the stream is at the end of the stream...
* [isSeekable](#isSeekable)() :  Returns whether or not the stream is seekable...
* [seek](#seek)() :  Seek to a position in the stream...
* [rewind](#rewind)() :  Seek to the beginning of the stream...
* [isWritable](#isWritable)() :  Returns whether or not the stream is writable...
* [write](#write)() :  Write data to the stream...
* [isReadable](#isReadable)() :  Returns whether or not the stream is readable...
* [read](#read)() :  Read data from the stream...
* [getContents](#getContents)() :  Returns the remaining contents in a string ...
* [getMetadata](#getMetadata)() :  Get stream metadata as an associative array or retrieve a specific key...

## Details

### Public methods

#### `__toString()`
  Reads all data from the stream into a string, from the beginning to end.  
 This method MUST attempt to seek to the beginning of the stream before  reading data and read the stream until the end is reached.  
 Warning: This could attempt to load a large amount of data into memory.  
 This method MUST NOT raise an exception in order to conform with PHP's  string casting operations.

##### Return type : `string`

<hr>

#### `close()`
  Closes the stream and any underlying resources.

<hr>

#### `detach()`
  Separates any underlying resources from the stream.  
 After the stream has been detached, the stream is in an unusable state.

<hr>

#### `getSize()`
  Get the size of the stream if known.

##### Return type : `?int`

<hr>

#### `tell()`
  Returns the current position of the file read/write pointer

##### Return type : `int`

<hr>

#### `eof()`
  Returns true if the stream is at the end of the stream.

##### Return type : `bool`

<hr>

#### `isSeekable()`
  Returns whether or not the stream is seekable.

##### Return type : `bool`

<hr>

#### `seek()`
  Seek to a position in the stream.

##### Parameters

* `int` `$offset`
* `int` `$whence = 0`

<hr>

#### `rewind()`
  Seek to the beginning of the stream.  
 If the stream is not seekable, this method will raise an exception;  otherwise, it will perform a seek(0).

<hr>

#### `isWritable()`
  Returns whether or not the stream is writable.

##### Return type : `bool`

<hr>

#### `write()`
  Write data to the stream.

##### Parameters

* `string` `$string`

##### Return type : `int`

<hr>

#### `isReadable()`
  Returns whether or not the stream is readable.

##### Return type : `bool`

<hr>

#### `read()`
  Read data from the stream.

##### Parameters

* `int` `$length`

##### Return type : `string`

<hr>

#### `getContents()`
  Returns the remaining contents in a string

##### Return type : `string`

<hr>

#### `getMetadata()`
  Get stream metadata as an associative array or retrieve a specific key.  
 The keys returned are identical to the keys returned from PHP's  stream_get_meta_data() function.

##### Parameters

* `?string` `$key = null`

##### Return type : `mixed`

<hr>


