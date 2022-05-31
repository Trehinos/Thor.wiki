# StreamInterface `interface`

**Namesepace** : `Thor\Stream\StreamInterface`

Describes a data stream.

Typically, an instance will wrap a PHP stream; this interface provides
a wrapper around the most common operations, including serialization of
the entire stream to a string.

## Public methods

### function __toString()
Reads all data from the stream into a string, from the beginning to end.

This method MUST attempt to seek to the beginning of the stream before
reading data and read the stream until the end is reached.

Warning: This could attempt to load a large amount of data into memory.

This method MUST NOT raise an exception in order to conform with PHP's
string casting operations.

#### Return type

string### function close()
Closes the stream and any underlying resources.

#### Return type

void### function detach()
Separates any underlying resources from the stream.

After the stream has been detached, the stream is in an unusable state.

#### Return type

### function getSize()
Get the size of the stream if known.

#### Return type

?int### function tell()
Returns the current position of the file read/write pointer

#### Return type

int### function eof()
Returns true if the stream is at the end of the stream.

#### Return type

bool### function isSeekable()
Returns whether or not the stream is seekable.

#### Return type

bool### function seek()
Seek to a position in the stream.

based on the seek offset. Valid values are identical to the built-in
PHP $whence values for `fseek()`.  SEEK_SET: Set position equal to
offset bytes SEEK_CUR: Set position to current location plus offset
SEEK_END: Set position to end-of-stream plus offset.

#### Parameters

* int $offset
* int $whence = 0

#### Return type

void### function rewind()
Seek to the beginning of the stream.

If the stream is not seekable, this method will raise an exception;
otherwise, it will perform a seek(0).

#### Return type

void### function isWritable()
Returns whether or not the stream is writable.

#### Return type

bool### function write()
Write data to the stream.

#### Parameters

* string $string

#### Return type

int### function isReadable()
Returns whether or not the stream is readable.

#### Return type

bool### function read()
Read data from the stream.

them. Fewer than $length bytes may be returned if underlying stream
call returns fewer bytes.
if no bytes are available.

#### Parameters

* int $length

#### Return type

string### function getContents()
Returns the remaining contents in a string

reading.

#### Return type

string### function getMetadata()
Get stream metadata as an associative array or retrieve a specific key.

The keys returned are identical to the keys returned from PHP's
stream_get_meta_data() function.

provided. Returns a specific key value if a key is provided and the
value is found, or null if the key is not found.

#### Parameters

* ?string $key = null

#### Return type

mixed
