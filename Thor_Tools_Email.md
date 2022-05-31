# Email `class`

**Namesepace** : `Thor\Tools\Email`



## Static methods

* [normalize](#normalize)() : 


## Public methods

* [__construct](#__construct)() : 

* [file](#file)() : 

* [from](#from)() : 

* [subject](#subject)() : 

* [rawMessage](#rawMessage)() : 

* [set](#set)() : 

* [header](#header)() : 

* [to](#to)() : 

* [getMessage](#getMessage)() : 

* [normalize](#normalize)() : 

* [send](#send)() : 

* [addPart](#addPart)() : 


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


