# Logger `final class`

**Namesepace** : `Thor\Debug\Logger`

Logger class for Thor.
Provides a static context to have a unique global Logger object.

## Static methods

### function setDefaultLogger : self
Sets the static Logger.

#### Parameters

* Thor\Debug\LogLevel $level = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = "Y-m-d H:i:s.v"

### function getLogLevel : Thor\Debug\LogLevel


### function logThrowable : string
Logs a Throwable : the message is written with an LogLevel::ERROR level.
The details are written with the LogLevel::DEBUG level.

#### Parameters

* Throwable $e

### function write : void
Writes a message with the static Logger.

#### Parameters

* Stringable|string $message
* Thor\Debug\LogLevel $level = (not string)
* array $context = []
* bool $print = false

### function get : self
Gets the current static Logger.

#### Parameters

* Thor\Debug\LogLevel $level = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = "Y-m-d H:i:s.v"

### function writeDebug : void
Writes data encoded into JSON with the static Logger.

#### Parameters

* string $label
* mixed $data
* Thor\Debug\LogLevel $level = (not string)


## Public methods

### function __construct : 


#### Parameters

* Thor\Debug\LogLevel $logLevel = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = ""
* ?string $filename = null

### function setDefaultLogger : self
Sets the static Logger.

#### Parameters

* Thor\Debug\LogLevel $level = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = "Y-m-d H:i:s.v"

### function getLogLevel : Thor\Debug\LogLevel


### function logThrowable : string
Logs a Throwable : the message is written with an LogLevel::ERROR level.
The details are written with the LogLevel::DEBUG level.

#### Parameters

* Throwable $e

### function write : void
Writes a message with the static Logger.

#### Parameters

* Stringable|string $message
* Thor\Debug\LogLevel $level = (not string)
* array $context = []
* bool $print = false

### function log : void


#### Parameters

* Thor\Debug\LogLevel $level
* Stringable|string $message
* array $context = []

### function get : self
Gets the current static Logger.

#### Parameters

* Thor\Debug\LogLevel $level = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = "Y-m-d H:i:s.v"

### function writeDebug : void
Writes data encoded into JSON with the static Logger.

#### Parameters

* string $label
* mixed $data
* Thor\Debug\LogLevel $level = (not string)

### function emergency : void


#### Parameters

* Stringable|string $message
* array $context = []

### function alert : void


#### Parameters

* Stringable|string $message
* array $context = []

### function critical : void


#### Parameters

* Stringable|string $message
* array $context = []

### function error : void


#### Parameters

* Stringable|string $message
* array $context = []

### function warning : void


#### Parameters

* Stringable|string $message
* array $context = []

### function notice : void


#### Parameters

* Stringable|string $message
* array $context = []

### function info : void


#### Parameters

* Stringable|string $message
* array $context = []

### function debug : void


#### Parameters

* Stringable|string $message
* array $context = []


