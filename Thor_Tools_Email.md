# Email `class`

> **FQN** : `Thor\Tools\Email`  

## Summary

### Class constants

* `UNIX_EOL` = '
'
* `MAIL_EOL` = '
'

### Static methods

* [normalize](#normalize)()

### Public methods

* [__construct](#__construct)()
* [file](#file)()
* [from](#from)()
* [subject](#subject)()
* [rawMessage](#rawMessage)()
* [set](#set)()
* [header](#header)()
* [to](#to)()
* [getMessage](#getMessage)()
* [send](#send)()
* [addPart](#addPart)()

## Details

### Static methods

#### `normalize()`
##### Parameters

* `string` `$message`

##### Return type : `string`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* `string` `$from`
* `string` `$subject`
* `string` `$rawMessage`
* `array` `$context = []`
* `array` `$headers = []`
* `int` `$type = 1`

<hr>

#### `file()`
##### Parameters

* `string` `$filepath`
* `?string` `$filename = null`

##### Return type : `array`

<hr>

#### `from()`
##### Parameters

* `?string` `$from = null`

##### Return type : `string`

<hr>

#### `subject()`
##### Parameters

* `?string` `$subject = null`

##### Return type : `string`

<hr>

#### `rawMessage()`
##### Parameters

* `?string` `$rawMessage = null`

##### Return type : `string`

<hr>

#### `set()`
##### Parameters

* `string` `$varName`
* `mixed` `$value = true`

##### Return type : `static`

<hr>

#### `header()`
##### Parameters

* `?string` `$header = null`
* `?string` `$value = null`

##### Return type : `array`

<hr>

#### `to()`
##### Parameters

* `?string` `$email`

##### Return type : `array`

<hr>

#### `getMessage()`
##### Return type : `string`

<hr>

#### `send()`
##### Return type : `bool`

<hr>

#### `addPart()`
##### Parameters

* `array` `$headers`
* `string` `$body`

##### Return type : `string`

<hr>


