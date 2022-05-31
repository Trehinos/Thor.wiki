# Email `class`

**Namespace** : `Thor\Tools\Email`

## Static methods

* [normalize](#normalize)()1

## Public methods

* [__construct](#__construct)()1
* [file](#file)()1
* [from](#from)()1
* [subject](#subject)()1
* [rawMessage](#rawMessage)()1
* [set](#set)()1
* [header](#header)()1
* [to](#to)()1
* [getMessage](#getMessage)()1
* [normalize](#normalize)()1
* [send](#send)()1
* [addPart](#addPart)()1

## Static methods

### `normalize()`
#### Parameters

* `string $message`

#### Return type : `string`


## Public methods

### `__construct()`
#### Parameters

* `string $from`
* `string $subject`
* `string $rawMessage`
* `array $context = []`
* `array $headers = []`
* `int $type = 1`

#### Return type : ``

### `file()`
#### Parameters

* `string $filepath`
* `?string $filename = null`

#### Return type : `array`

### `from()`
#### Parameters

* `?string $from = null`

#### Return type : `string`

### `subject()`
#### Parameters

* `?string $subject = null`

#### Return type : `string`

### `rawMessage()`
#### Parameters

* `?string $rawMessage = null`

#### Return type : `string`

### `set()`
#### Parameters

* `string $varName`
* `mixed $value = true`

#### Return type : `static`

### `header()`
#### Parameters

* `?string $header = null`
* `?string $value = null`

#### Return type : `array`

### `to()`
#### Parameters

* `?string $email`

#### Return type : `array`

### `getMessage()`
#### Return type : `string`

### `normalize()`
#### Parameters

* `string $message`

#### Return type : `string`

### `send()`
#### Return type : `bool`

### `addPart()`
#### Parameters

* `array $headers`
* `string $body`

#### Return type : `string`


