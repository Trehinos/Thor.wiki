# LoggerInterface `interface`

**Namespace** : `Thor\Debug\LoggerInterface`

Describes a logger instance.
The message MUST be a
## Public methods

* [emergency](#emergency)() : System is unusable.
* [alert](#alert)() : Action must be taken immediately.
Example: Entire 
* [critical](#critical)() : Critical conditions.
Example: Application componen
* [error](#error)() : Runtime errors that do not require immediate actio
* [warning](#warning)() : Exceptional occurrences that are not errors.
Examp
* [notice](#notice)() : Normal but significant events.
* [info](#info)() : Interesting events.
Example: User logs in, SQL log
* [debug](#debug)() : Detailed debug information.
* [log](#log)() : Logs with an arbitrary level.

## Public methods

### `emergency()`
System is unusable.

#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `alert()`
Action must be taken immediately.
Example: Entire website down, database unavailable, etc. This should
trigger the SMS alerts and wake you up.

#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `critical()`
Critical conditions.
Example: Application component unavailable, unexpected exception.

#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `error()`
Runtime errors that do not require immediate action but should typically
be logged and monitored.

#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `warning()`
Exceptional occurrences that are not errors.
Example: Use of deprecated APIs, poor use of an API, undesirable things
that are not necessarily wrong.

#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `notice()`
Normal but significant events.

#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `info()`
Interesting events.
Example: User logs in, SQL logs.

#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `debug()`
Detailed debug information.

#### Parameters

* `Stringable|string $message`
* `array $context = []`

### `log()`
Logs with an arbitrary level.

#### Parameters

* `Thor\Debug\LogLevel $level`
* `Stringable|string $message`
* `array $context = []`


