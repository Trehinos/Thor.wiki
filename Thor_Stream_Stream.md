# Stream `class`

**Namesepace** : `Thor\Stream\Stream`

Provides an object-oriented style for stream operations.

## Static methods

### function copyToString()
Copy the content of the Stream into the returned string.

#### Parameters

* Thor\Stream\StreamInterface $stream
* int $maxLen = -1

#### Return type

string### function copyToStream()
Copy a Stream into another Stream.

#### Parameters

* Thor\Stream\StreamInterface $source
* Thor\Stream\StreamInterface $dest
* int $maxLen = -1
* int $bufferSize = 8192

#### Return type

void### function createFromResource()
Creates a new Stream object from resource.

#### Parameters

*  $resource

#### Return type

self### function create()
Creates a new readable Stream on `php://temp` with specified data.

#### Parameters

* string $data

#### Return type

self### function createFromFile()
Opens a file and returns the corresponding Stream.

#### Parameters

* string $filename
* string $mode

#### Return type

self### function openFile()
Open a file and returns the resource stream.

This is a utility function.

#### Parameters

* string $filename
* string $mode

#### Return type


## Public methods

### function __construct()


#### Parameters

*  $stream
* array $options = []

#### Return type

### function copyToString()
Copy the content of the Stream into the returned string.

#### Parameters

* Thor\Stream\StreamInterface $stream
* int $maxLen = -1

#### Return type

string### function eof()


#### Return type

bool### function read()


#### Parameters

* int $length

#### Return type

string### function isReadable()


#### Return type

bool### function getMetadata()


#### Parameters

* ?string $key = null

#### Return type

mixed### function copyToStream()
Copy a Stream into another Stream.

#### Parameters

* Thor\Stream\StreamInterface $source
* Thor\Stream\StreamInterface $dest
* int $maxLen = -1
* int $bufferSize = 8192

#### Return type

void### function write()


#### Parameters

* string $string

#### Return type

int### function isWritable()


#### Return type

bool### function createFromResource()
Creates a new Stream object from resource.

#### Parameters

*  $resource

#### Return type

self### function create()
Creates a new readable Stream on `php://temp` with specified data.

#### Parameters

* string $data

#### Return type

self### function createFromFile()
Opens a file and returns the corresponding Stream.

#### Parameters

* string $filename
* string $mode

#### Return type

self### function openFile()
Open a file and returns the resource stream.

This is a utility function.

#### Parameters

* string $filename
* string $mode

#### Return type

### function rewind()


#### Return type

void### function seek()


#### Parameters

* int $offset
* int $whence = 0

#### Return type

void### function isSeekable()


#### Return type

bool### function __destruct()


#### Return type

### function close()


#### Return type

void### function detach()


#### Return type

### function __toString()


#### Return type

string### function getContents()


#### Return type

string### function getSize()


#### Return type

?int### function tell()


#### Return type

int
