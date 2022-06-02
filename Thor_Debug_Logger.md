# Logger `final class`

> **FQN** : `Thor\Debug\Logger`  
> **Implements** : [LoggerInterface](Thor_Debug_LoggerInterface)  

  Logger class for Thor.  Provides a static context to have a unique global Logger object.

## Summary

### Static methods

* [setDefaultLogger](#setDefaultLogger)() :  Sets the static Logger...
* [getLogLevel](#getLogLevel)()
* [logThrowable](#logThrowable)() :  Logs a Throwable : the message is written with an LogLevel::ERROR level...
* [write](#write)() :  Writes a message with the static Logger...
* [get](#get)() :  Gets the current static Logger...
* [writeDebug](#writeDebug)() :  Writes data encoded into JSON with the static Logger...

### Public methods

* [__construct](#__construct)()
* [log](#log)() :  Logs with an arbitrary level...
* [emergency](#emergency)() :  System is unusable...
* [alert](#alert)() :  Action must be taken immediately...
* [critical](#critical)() :  Critical conditions...
* [error](#error)() :  Runtime errors that do not require immediate action but should typically  ...
* [warning](#warning)() :  Exceptional occurrences that are not errors...
* [notice](#notice)() :  Normal but significant events...
* [info](#info)() :  Interesting events...
* [debug](#debug)() :  Detailed debug information...

## Details

### Static methods

#### `setDefaultLogger()`
  Sets the static Logger.

##### Parameters

* [LogLevel](Thor_Debug_LogLevel) `$level = (...)`
* `string` `$basePath = "/home/seb/thor2/thor/Debug/../"`
* `string` `$dateFormat = "Y-m-d H:i:s.v"`

##### Return type : `self`

<hr>

#### `getLogLevel()`
##### Return type : [LogLevel](Thor_Debug_LogLevel)

<hr>

#### `logThrowable()`
  Logs a Throwable : the message is written with an LogLevel::ERROR level.  The details are written with the LogLevel::DEBUG level.

##### Parameters

* `Throwable` `$e`

##### Return type : `string`

<hr>

#### `write()`
  Writes a message with the static Logger.

##### Parameters

* `Stringable`|`string` `$message`
* [LogLevel](Thor_Debug_LogLevel) `$level = (...)`
* `array` `$context = []`
* `bool` `$print = false`

<hr>

#### `get()`
  Gets the current static Logger.

##### Parameters

* [LogLevel](Thor_Debug_LogLevel) `$level = (...)`
* `string` `$basePath = "/home/seb/thor2/thor/Debug/../"`
* `string` `$dateFormat = "Y-m-d H:i:s.v"`

##### Return type : `self`

<hr>

#### `writeDebug()`
  Writes data encoded into JSON with the static Logger.

##### Parameters

* `string` `$label`
* `mixed` `$data`
* [LogLevel](Thor_Debug_LogLevel) `$level = (...)`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [LogLevel](Thor_Debug_LogLevel) `$logLevel = (...)`
* `string` `$basePath = "/home/seb/thor2/thor/Debug/../"`
* `string` `$dateFormat = ""`
* `?string` `$filename = null`

<hr>

#### `log()`
  Logs with an arbitrary level.

##### Parameters

* [LogLevel](Thor_Debug_LogLevel) `$level`
* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>

#### `emergency()`
  System is unusable.

##### Parameters

* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>

#### `alert()`
  Action must be taken immediately.  
 Example: Entire website down, database unavailable, etc. This should  trigger the SMS alerts and wake you up.

##### Parameters

* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>

#### `critical()`
  Critical conditions.  
 Example: Application component unavailable, unexpected exception.

##### Parameters

* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>

#### `error()`
  Runtime errors that do not require immediate action but should typically  be logged and monitored.

##### Parameters

* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>

#### `warning()`
  Exceptional occurrences that are not errors.  
 Example: Use of deprecated APIs, poor use of an API, undesirable things  that are not necessarily wrong.

##### Parameters

* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>

#### `notice()`
  Normal but significant events.

##### Parameters

* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>

#### `info()`
  Interesting events.  
 Example: User logs in, SQL logs.

##### Parameters

* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>

#### `debug()`
  Detailed debug information.

##### Parameters

* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>


