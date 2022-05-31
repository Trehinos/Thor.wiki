# DaemonCommand `final class`

**Namesepace** : `Thor\Framework\Commands\DaemonCommand`

This Command contains all daemons related Thor-Api commands :
- daemon/start
- daemon/stop
- damon/reset
- daemon/status
- daemon/kill

## Static methods

* [getArgs](#getArgs)() : Get arguments of this command with values from the command line.


## Public methods

* [__construct](#__construct)() : 

* [daemonStart](#daemonStart)() : 

* [daemonReset](#daemonReset)() : 

* [daemonRun](#daemonRun)() : 

* [daemonStop](#daemonStop)() : 

* [daemonStatus](#daemonStatus)() : 

* [daemonKill](#daemonKill)() : 

* [getArgs](#getArgs)() : Get arguments of this command with values from the command line.

* [set](#set)() : Set an argument of this command.

* [get](#get)() : Get an argument of this command.

* [error](#error)() : Displays an error and stops the execution of the program.

* [usage](#usage)() : Display this command's usage.  
  Uses CliKernel->displayCommandUsage().

* [help](#help)() : Display this command's help.  
  Uses CliKernel->displayCommandDescription().


## Static methods

### `getArgs()`
Get arguments of this command with values from the command line.

#### Parameters

* `array $argumentsFromCommandLine`
* `array $argsSpec`

#### Return type : `array`


## Public methods

### `__construct()`


#### Parameters

* `string $command`
* `array $args`
* `Thor\Cli\CliKernel $kernel`

#### Return type : ``

### `daemonStart()`


#### Return type : ``

### `daemonReset()`


#### Return type : ``

### `daemonRun()`


#### Return type : ``

### `daemonStop()`


#### Return type : ``

### `daemonStatus()`


#### Return type : ``

### `daemonKill()`


#### Return type : ``

### `getArgs()`
Get arguments of this command with values from the command line.

#### Parameters

* `array $argumentsFromCommandLine`
* `array $argsSpec`

#### Return type : `array`

### `set()`
Set an argument of this command.

#### Parameters

* `string $arg`
* `string|bool $value = true`

#### Return type : `void`

### `get()`
Get an argument of this command.

#### Parameters

* `string $arg`

#### Return type : `string|bool|null`

### `error()`
Displays an error and stops the execution of the program.

#### Parameters

* `string $title`
* `string $message`
* `bool $displayUsage = false`
* `bool $displayHelp = false`

#### Return type : `never`

### `usage()`
Display this command's usage.  
  Uses CliKernel->displayCommandUsage().

#### Parameters

* `?string $name = null`

#### Return type : `void`

### `help()`
Display this command's help.  
  Uses CliKernel->displayCommandDescription().

#### Parameters

* `?string $name = null`

#### Return type : `void`


