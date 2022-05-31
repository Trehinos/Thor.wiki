# CoreCommand `final class`

**Namesepace** : `Thor\Framework\Commands\CoreCommand`

This Command class Contains main commands of Thor-Api commands :
- clear/cache
- clear/logs
- core/setup
- core/update
- route/set
- route/list

## Static methods

### function loadDaemons()


#### Return type

array### function getArgs()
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

### function routeSet()


#### Return type

void### function setEnv()


#### Return type

void### function setup()


#### Return type

void### function routeList()


#### Return type

void### function clearCache()


#### Return type

void### function clearLogs()


#### Return type

void### function update()


#### Return type

void### function getArgs()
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
