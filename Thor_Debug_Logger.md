# Logger `final class`

**Namespace** : `Thor\Debug\Logger`

Logger class for Thor.
Provides a static context to have a unique global Logger object.

## Static methods

* [setDefaultLogger](#setDefaultLogger)() : Sets the static Logger.
* [getLogLevel](#getLogLevel)()
* [logThrowable](#logThrowable)() : Logs a Throwable : the message is written with an LogLevel::ERROR level.
The details are written with the LogLevel::DEBUG level.
* [write](#write)() : Writes a message with the static Logger.
* [get](#get)() : Gets the current static Logger.
* [writeDebug](#writeDebug)() : Writes data encoded into JSON with the static Logger.

## Public methods

* [__construct](#__construct)()
* [setDefaultLogger](#setDefaultLogger)() : Sets the static Logger.
* [getLogLevel](#getLogLevel)()
* [logThrowable](#logThrowable)() : Logs a Throwable : the message is written with an LogLevel::ERROR level.
The details are written with the LogLevel::DEBUG level.
* [write](#write)() : Writes a message with the static Logger.
* [log](#log)()
* [get](#get)() : Gets the current static Logger.
* [writeDebug](#writeDebug)() : Writes data encoded into JSON with the static Logger.
* [emergency](#emergency)()
* [alert](#alert)()
* [critical](#critical)()
* [error](#error)()
* [warning](#warning)()
* [notice](#notice)()
* [info](#info)()
* [debug](#debug)()

## Static methods

### `setDefaultLogger()`
Sets the static Logger.

#### Parameters

* `Thor\Debug\LogLevel $level = (...)`
* `string $basePath = "/home/seb/thor2/thor/Debug/../"`
* `string $dateFormat = "Y-m-d H:i:s.v"`

#### Return type : `self`

### `getLogLevel()`
#### Return type : `Thor\Debug\LogLevel`

### `logThrowable()`
Logs a Throwable : the message is written with an LogLevel::ERROR level.
The details are written with the LogLevel::DEBUG level.

#### Parameters

* `Throwable $e`

#### Return type : `string`

### `write()`
Writes a message with the static Logger.

#### Parameters

* `Stringable|string $message`
* `Thor\Debug\LogLevel $level = (...)`
* `array $context = []`
* `bool $print = false`

### `get()`
Gets the current static Logger.

#### Parameters

* `Thor\Debug\LogLevel $level = (...)`
* `string $basePath = "/home/seb/thor2/thor/Debug/../"`
* `string $dateFormat = "Y-m-d H:i:s.v"`

#### Return type : `self`

### `writeDebug()`
Writes data encoded into JSON with the static Logger.

#### Parameters

* `string $label`
* `mixed $data`
* `Thor\Debug\LogLevel $level = (...)`


## Public methods

### `__construct()`
#### Parameters

* `Thor\Debug\LogLevel $logLevel = (...)`
* `string $basePath = "/home/seb/thor2/thor/Debug/../"`
* `string $dateFormat = ""`
* `?string $filename = null`

### `setDefaultLogger()`
Sets the static Logger.

#### Parameters

* `Thor\Debug\LogLevel $level = (...)`
* `string $basePath = "/home/seb/thor2/thor/Debug/../"`
* `string $dateFormat = "Y-m-d H:i:s.v"`

#### Return type : `self`

### `getLogLevel()`
#### Return type : `Thor\Debug\LogLevel`

### `logThrowable()`
Logs a Throwable : the message is written with an LogLevel::ERROR level.
The details are written with the LogLevel::DEBUG level.

#### Parameters

* `Throwable $e`

#### Return type : `string`

### `write()`
Writes a message with the static Logger.

#### Parameters

* `Stringable|string $message`
* `Thor\Debug\LogLevel $level = (...)`
* `array $context = []`
* `bool $print = false`

### `log()`
#### Parameters

* `Thor\Debug\LogLevel $level`
* `Stringable|string $message`
* `array $context = []`

### `get()`
Gets the current static Logger.

#### Parameters

* `Thor\Debug\LogLevel $level = (...)`
* `string $basePath = "/home/seb/thor2/thor/Debug/../"`
* `string $dateFormat = "Y-m-d H:i:s.v"`

#### Return type : `self`

### `writeDebug()`
Writes data encoded into JSON with the static Logger.

#### Parameters

* `string $label`
* `mixed $data`
* `Thor\Debug\LogLevel $level = (...)`

### `emergency()`
#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `alert()`
#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `critical()`
#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `error()`
#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `warning()`
#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `notice()`
#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `info()`
#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `debug()`
#### Parameters

* `Stringable|string $message`
* `array $context = []`


