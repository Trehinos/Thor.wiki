# UploadedFile `class`

**Namespace** : `Thor\Http\Request\UploadedFile`

This class can be used to manage files uploaded by an HTML form...
## Static methods

* [normalizeFiles](#normalizeFiles)() : Translate the original $_FILES[field][name] = [...
* [createUploadedFileFromSpec](#createUploadedFileFromSpec)()
* [normalizeNestedFileSpec](#normalizeNestedFileSpec)()

## Public methods

* [__construct](#__construct)()
* [normalizeFiles](#normalizeFiles)() : Translate the original $_FILES[field][name] = [...
* [getStream](#getStream)()
* [moveTo](#moveTo)()
* [getSize](#getSize)()
* [getError](#getError)()
* [getClientFilename](#getClientFilename)()
* [getClientMediaType](#getClientMediaType)()

## Static methods

### `normalizeFiles()`
Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).

#### Parameters

* `array $files`

#### Return type : `array`

<hr>

### `createUploadedFileFromSpec()`
#### Parameters

* `array $value`

#### Return type : `Thor\Http\Request\UploadedFile|array`

<hr>

### `normalizeNestedFileSpec()`
#### Parameters

* `array $files = []`

#### Return type : `array`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `Thor\Stream\StreamInterface $stream`
* `?int $size`
* `Thor\Http\Request\UploadError $errorStatus`
* `?string $clientFilename = null`
* `?string $clientMediaType = null`

<hr>

### `normalizeFiles()`
Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).

#### Parameters

* `array $files`

#### Return type : `array`

<hr>

### `getStream()`
#### Return type : `Thor\Stream\StreamInterface`

<hr>

### `moveTo()`
#### Parameters

* `string $targetPath`

<hr>

### `getSize()`
#### Return type : `?int`

<hr>

### `getError()`
#### Return type : `Thor\Http\Request\UploadError`

<hr>

### `getClientFilename()`
#### Return type : `?string`

<hr>

### `getClientMediaType()`
#### Return type : `?string`

<hr>


