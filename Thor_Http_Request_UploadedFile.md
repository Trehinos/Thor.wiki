# UploadedFile `class`

**Namespace** : `Thor\Http\Request\UploadedFile`

This class can be used to manage files uploaded by an HTML form.

## Static methods

* [normalizeFiles](#normalizeFiles)() : Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).
* [createUploadedFileFromSpec](#createUploadedFileFromSpec)()1
* [normalizeNestedFileSpec](#normalizeNestedFileSpec)()1

## Public methods

* [__construct](#__construct)()1
* [normalizeFiles](#normalizeFiles)() : Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).
* [getStream](#getStream)()1
* [moveTo](#moveTo)()1
* [getSize](#getSize)()1
* [getError](#getError)()1
* [getClientFilename](#getClientFilename)()1
* [getClientMediaType](#getClientMediaType)()1

## Static methods

### `normalizeFiles()`
Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).

#### Parameters

* `array $files`

#### Return type : `array`

### `createUploadedFileFromSpec()`
#### Parameters

* `array $value`

#### Return type : `Thor\Http\Request\UploadedFile|array`

### `normalizeNestedFileSpec()`
#### Parameters

* `array $files = []`

#### Return type : `array`


## Public methods

### `__construct()`
#### Parameters

* `Thor\Stream\StreamInterface $stream`
* `?int $size`
* `Thor\Http\Request\UploadError $errorStatus`
* `?string $clientFilename = null`
* `?string $clientMediaType = null`

#### Return type : ``

### `normalizeFiles()`
Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).

#### Parameters

* `array $files`

#### Return type : `array`

### `getStream()`
#### Return type : `Thor\Stream\StreamInterface`

### `moveTo()`
#### Parameters

* `string $targetPath`

#### Return type : `void`

### `getSize()`
#### Return type : `?int`

### `getError()`
#### Return type : `Thor\Http\Request\UploadError`

### `getClientFilename()`
#### Return type : `?string`

### `getClientMediaType()`
#### Return type : `?string`


