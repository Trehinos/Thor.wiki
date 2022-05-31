# LoggerInterface `interface`

**Namesepace** : `Thor\Debug\LoggerInterface`

Describes a logger instance.    
    
The message MUST be a string or object implementing __toString().    
    
The message MAY contain placeholders in the form: {foo} where foo    
will be replaced by the context data in key "foo".    
    
The context array can contain arbitrary data, the only assumption that    
can be made by implementors is that if an Exception instance is given    
to produce a stack trace, it MUST be in a key named "exception".    
    
See https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md    
for the full interface specification.

## Public methods

* [emergency](#emergency)() : System is unusable.

* [alert](#alert)() : Action must be taken immediately.    
    
Example: Entire website down, database unavailable, etc. This should    
trigger the SMS alerts and wake you up.

* [critical](#critical)() : Critical conditions.    
    
Example: Application component unavailable, unexpected exception.

* [error](#error)() : Runtime errors that do not require immediate action but should typically    
be logged and monitored.

* [warning](#warning)() : Exceptional occurrences that are not errors.    
    
Example: Use of deprecated APIs, poor use of an API, undesirable things    
that are not necessarily wrong.

* [notice](#notice)() : Normal but significant events.

* [info](#info)() : Interesting events.    
    
Example: User logs in, SQL logs.

* [debug](#debug)() : Detailed debug information.

* [log](#log)() : Logs with an arbitrary level.


## Public methods

### emergency()
System is unusable.

#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void

### alert()
Action must be taken immediately.    
    
Example: Entire website down, database unavailable, etc. This should    
trigger the SMS alerts and wake you up.

#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void

### critical()
Critical conditions.    
    
Example: Application component unavailable, unexpected exception.

#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void

### error()
Runtime errors that do not require immediate action but should typically    
be logged and monitored.

#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void

### warning()
Exceptional occurrences that are not errors.    
    
Example: Use of deprecated APIs, poor use of an API, undesirable things    
that are not necessarily wrong.

#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void

### notice()
Normal but significant events.

#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void

### info()
Interesting events.    
    
Example: User logs in, SQL logs.

#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void

### debug()
Detailed debug information.

#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void

### log()
Logs with an arbitrary level.

#### Parameters

* Thor\Debug\LogLevel $level
* Stringable|string $message
* array $context = []

#### Return type

void


