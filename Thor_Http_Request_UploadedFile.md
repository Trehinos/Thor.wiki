# UploadedFile `class`

**Namesepace** : `Thor\Http\Request\UploadedFile`

This class can be used to manage files uploaded by an HTML form.

## Static methods

### function normalizeFiles : array
Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).

#### Parameters

* array $files

### function createUploadedFileFromSpec : Thor\Http\Request\UploadedFile|array


#### Parameters

* array $value

### function normalizeNestedFileSpec : array


#### Parameters

* array $files = []


## Public methods

### function __construct : 


#### Parameters

* Thor\Stream\StreamInterface $stream
* ?int $size
* Thor\Http\Request\UploadError $errorStatus
* ?string $clientFilename = null
* ?string $clientMediaType = null

### function normalizeFiles : array
Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).

#### Parameters

* array $files

### function getStream : Thor\Stream\StreamInterface


### function moveTo : void


#### Parameters

* string $targetPath

### function getSize : ?int


### function getError : Thor\Http\Request\UploadError


### function getClientFilename : ?string


### function getClientMediaType : ?string



