# Logger `final class`

**Namesepace** : `Thor\Debug\Logger`

Logger class for Thor.
Provides a static context to have a unique global Logger object.

## Static methods

### function setDefaultLogger()
Sets the static Logger.

#### Parameters

* Thor\Debug\LogLevel $level = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = "Y-m-d H:i:s.v"

#### Return type

self### function getLogLevel()


#### Return type

Thor\Debug\LogLevel### function logThrowable()
Logs a Throwable : the message is written with an LogLevel::ERROR level.
The details are written with the LogLevel::DEBUG level.

#### Parameters

* Throwable $e

#### Return type

string### function write()
Writes a message with the static Logger.

#### Parameters

* Stringable|string $message
* Thor\Debug\LogLevel $level = (not string)
* array $context = []
* bool $print = false

#### Return type

void### function get()
Gets the current static Logger.

#### Parameters

* Thor\Debug\LogLevel $level = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = "Y-m-d H:i:s.v"

#### Return type

self### function writeDebug()
Writes data encoded into JSON with the static Logger.

#### Parameters

* string $label
* mixed $data
* Thor\Debug\LogLevel $level = (not string)

#### Return type

void
## Public methods

### function __construct()


#### Parameters

* Thor\Debug\LogLevel $logLevel = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = ""
* ?string $filename = null

#### Return type

### function setDefaultLogger()
Sets the static Logger.

#### Parameters

* Thor\Debug\LogLevel $level = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = "Y-m-d H:i:s.v"

#### Return type

self### function getLogLevel()


#### Return type

Thor\Debug\LogLevel### function logThrowable()
Logs a Throwable : the message is written with an LogLevel::ERROR level.
The details are written with the LogLevel::DEBUG level.

#### Parameters

* Throwable $e

#### Return type

string### function write()
Writes a message with the static Logger.

#### Parameters

* Stringable|string $message
* Thor\Debug\LogLevel $level = (not string)
* array $context = []
* bool $print = false

#### Return type

void### function log()


#### Parameters

* Thor\Debug\LogLevel $level
* Stringable|string $message
* array $context = []

#### Return type

void### function get()
Gets the current static Logger.

#### Parameters

* Thor\Debug\LogLevel $level = (not string)
* string $basePath = "/home/seb/thor2/thor/Debug/../"
* string $dateFormat = "Y-m-d H:i:s.v"

#### Return type

self### function writeDebug()
Writes data encoded into JSON with the static Logger.

#### Parameters

* string $label
* mixed $data
* Thor\Debug\LogLevel $level = (not string)

#### Return type

void### function emergency()


#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void### function alert()


#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void### function critical()


#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void### function error()


#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void### function warning()


#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void### function notice()


#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void### function info()


#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void### function debug()


#### Parameters

* Stringable|string $message
* array $context = []

#### Return type

void
