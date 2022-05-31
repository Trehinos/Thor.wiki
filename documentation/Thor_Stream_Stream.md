# Stream `class`

**Namesepace** : `Thor\Stream\Stream`

Provides an object-oriented style for stream operations.

## Static methods

### function copyToString : string
Copy the content of the Stream into the returned string.

#### Parameters

* Thor\Stream\StreamInterface $stream
* int $maxLen = -1

### function copyToStream : void
Copy a Stream into another Stream.

#### Parameters

* Thor\Stream\StreamInterface $source
* Thor\Stream\StreamInterface $dest
* int $maxLen = -1
* int $bufferSize = 8192

### function createFromResource : self
Creates a new Stream object from resource.

#### Parameters

*  $resource

### function create : self
Creates a new readable Stream on `php://temp` with specified data.

#### Parameters

* string $data

### function createFromFile : self
Opens a file and returns the corresponding Stream.

#### Parameters

* string $filename
* string $mode

### function openFile : 
Open a file and returns the resource stream.

This is a utility function.

#### Parameters

* string $filename
* string $mode


## Public methods

### function __construct : 


#### Parameters

*  $stream
* array $options = []

### function copyToString : string
Copy the content of the Stream into the returned string.

#### Parameters

* Thor\Stream\StreamInterface $stream
* int $maxLen = -1

### function eof : bool


### function read : string


#### Parameters

* int $length

### function isReadable : bool


### function getMetadata : mixed


#### Parameters

* ?string $key = null

### function copyToStream : void
Copy a Stream into another Stream.

#### Parameters

* Thor\Stream\StreamInterface $source
* Thor\Stream\StreamInterface $dest
* int $maxLen = -1
* int $bufferSize = 8192

### function write : int


#### Parameters

* string $string

### function isWritable : bool


### function createFromResource : self
Creates a new Stream object from resource.

#### Parameters

*  $resource

### function create : self
Creates a new readable Stream on `php://temp` with specified data.

#### Parameters

* string $data

### function createFromFile : self
Opens a file and returns the corresponding Stream.

#### Parameters

* string $filename
* string $mode

### function openFile : 
Open a file and returns the resource stream.

This is a utility function.

#### Parameters

* string $filename
* string $mode

### function rewind : void


### function seek : void


#### Parameters

* int $offset
* int $whence = 0

### function isSeekable : bool


### function __destruct : 


### function close : void


### function detach : 


### function __toString : string


### function getContents : string


### function getSize : ?int


### function tell : int



