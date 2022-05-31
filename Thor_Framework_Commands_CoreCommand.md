# CoreCommand `final class`

**Namespace** : `Thor\Framework\Commands\CoreCommand`

This Command class Contains main commands of Thor-Api commands :
- clear/cache
- clear/logs
- core/setup
- core/update
- route/set
- route/list

## Static methods

* [loadDaemons](#loadDaemons)()
* [getArgs](#getArgs)() : Get arguments of this command with values from the command line.

## Public methods

* [__construct](#__construct)()
* [routeSet](#routeSet)()
* [setEnv](#setEnv)()
* [setup](#setup)()
* [routeList](#routeList)()
* [clearCache](#clearCache)()
* [clearLogs](#clearLogs)()
* [update](#update)()
* [getArgs](#getArgs)() : Get arguments of this command with values from the command line.
* [set](#set)() : Set an argument of this command.
* [get](#get)() : Get an argument of this command.
* [error](#error)() : Displays an error and stops the execution of the program.
* [usage](#usage)() : Display this command's usage.  
  Uses CliKernel->displayCommandUsage().
* [help](#help)() : Display this command's help.  
  Uses CliKernel->displayCommandDescription().

## Static methods

### `loadDaemons()`
#### Return type : `array`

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

### `routeSet()`
### `setEnv()`
### `setup()`
### `routeList()`
### `clearCache()`
### `clearLogs()`
### `update()`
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

### `help()`
Display this command's help.  
  Uses CliKernel->displayCommandDescription().

#### Parameters

* `?string $name = null`


