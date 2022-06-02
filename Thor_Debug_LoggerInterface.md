# LoggerInterface `interface`

> **FQN** : `Thor\Debug\LoggerInterface`  

  Describes a logger instance.  
 The message MUST be a string or object implementing __toString().  
 The message MAY contain placeholders in the form: {foo} where foo  will be replaced by the context data in key "foo".  
 The context array can contain arbitrary data, the only assumption that  can be made by implementors is that if an Exception instance is given  to produce a stack trace, it MUST be in a key named "exception".  
 See https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md  for the full interface specification.

## Summary

### Public methods

* [emergency](#emergency)() :  System is unusable...
* [alert](#alert)() :  Action must be taken immediately...
* [critical](#critical)() :  Critical conditions...
* [error](#error)() :  Runtime errors that do not require immediate action but should typically  ...
* [warning](#warning)() :  Exceptional occurrences that are not errors...
* [notice](#notice)() :  Normal but significant events...
* [info](#info)() :  Interesting events...
* [debug](#debug)() :  Detailed debug information...
* [log](#log)() :  Logs with an arbitrary level...

## Details

### Public methods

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

#### `log()`
  Logs with an arbitrary level.

##### Parameters

* [LogLevel](Thor_Debug_LogLevel) `$level`
* `Stringable`|`string` `$message`
* `array` `$context = []`

<hr>


