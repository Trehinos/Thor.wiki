# DaemonCommand `final class`

**Namesepace** : `Thor\Framework\Commands\DaemonCommand`

This Command contains all daemons related Thor-Api commands :
- daemon/start
- daemon/stop
- damon/reset
- daemon/status
- daemon/kill

## Static methods

### function getArgs()
Get arguments of this command with values from the command line.

#### Parameters

* array $argumentsFromCommandLine
* array $argsSpec

#### Return type

array
## Public methods

### function __construct()


#### Parameters

* string $command
* array $args
* Thor\Cli\CliKernel $kernel

#### Return type

### function daemonStart()


#### Return type

### function daemonReset()


#### Return type

### function daemonRun()


#### Return type

### function daemonStop()


#### Return type

### function daemonStatus()


#### Return type

### function daemonKill()


#### Return type

### function getArgs()
Get arguments of this command with values from the command line.

#### Parameters

* array $argumentsFromCommandLine
* array $argsSpec

#### Return type

array### function set()
Set an argument of this command.

#### Parameters

* string $arg
* string|bool $value = true

#### Return type

void### function get()
Get an argument of this command.

#### Parameters

* string $arg

#### Return type

string|bool|null### function error()
Displays an error and stops the execution of the program.

#### Parameters

* string $title
* string $message
* bool $displayUsage = false
* bool $displayHelp = false

#### Return type

never### function usage()
Display this command's usage.

Uses CliKernel->displayCommandUsage().

#### Parameters

* ?string $name = null

#### Return type

void### function help()
Display this command's help.

Uses CliKernel->displayCommandDescription().

#### Parameters

* ?string $name = null

#### Return type

void
