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

### function loadDaemons : array


### function getArgs : array
Get arguments of this command with values from the command line.

#### Parameters

* array $argumentsFromCommandLine
* array $argsSpec


## Public methods

### function __construct : 


#### Parameters

* string $command
* array $args
* Thor\Cli\CliKernel $kernel

### function routeSet : void


### function setEnv : void


### function setup : void


### function routeList : void


### function clearCache : void


### function clearLogs : void


### function update : void


### function getArgs : array
Get arguments of this command with values from the command line.

#### Parameters

* array $argumentsFromCommandLine
* array $argsSpec

### function set : void
Set an argument of this command.

#### Parameters

* string $arg
* string|bool $value = true

### function get : string|bool|null
Get an argument of this command.

#### Parameters

* string $arg

### function error : never
Displays an error and stops the execution of the program.

#### Parameters

* string $title
* string $message
* bool $displayUsage = false
* bool $displayHelp = false

### function usage : void
Display this command's usage.

Uses CliKernel->displayCommandUsage().

#### Parameters

* ?string $name = null

### function help : void
Display this command's help.

Uses CliKernel->displayCommandDescription().

#### Parameters

* ?string $name = null


