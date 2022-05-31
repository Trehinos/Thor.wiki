# UploadedFile `class`

**Namesepace** : `Thor\Http\Request\UploadedFile`

This class can be used to manage files uploaded by an HTML form.

## Static methods

### function normalizeFiles()
Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).

#### Parameters

* array $files

#### Return type

array### function createUploadedFileFromSpec()


#### Parameters

* array $value

#### Return type

Thor\Http\Request\UploadedFile|array### function normalizeNestedFileSpec()


#### Parameters

* array $files = []

#### Return type

array
## Public methods

### function __construct()


#### Parameters

* Thor\Stream\StreamInterface $stream
* ?int $size
* Thor\Http\Request\UploadError $errorStatus
* ?string $clientFilename = null
* ?string $clientMediaType = null

#### Return type

### function normalizeFiles()
Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).

#### Parameters

* array $files

#### Return type

array### function getStream()


#### Return type

Thor\Stream\StreamInterface### function moveTo()


#### Parameters

* string $targetPath

#### Return type

void### function getSize()


#### Return type

?int### function getError()


#### Return type

Thor\Http\Request\UploadError### function getClientFilename()


#### Return type

?string### function getClientMediaType()


#### Return type

?string
