# DaemonCommand `final class`

**Namespace** : `Thor\Framework\Commands\DaemonCommand`

...
## Static methods

* [getArgs](#getArgs)() : Get arguments of this command with values from the command line...

## Public methods

* [__construct](#__construct)()
* [daemonStart](#daemonStart)()
* [daemonReset](#daemonReset)()
* [daemonRun](#daemonRun)()
* [daemonStop](#daemonStop)()
* [daemonStatus](#daemonStatus)()
* [daemonKill](#daemonKill)()
* [getArgs](#getArgs)() : Get arguments of this command with values from the command line...
* [set](#set)() : Set an argument of this command...
* [get](#get)() : Get an argument of this command...
* [error](#error)() : Displays an error and stops the execution of the program...
* [usage](#usage)() : Display this command's usage...
* [help](#help)() : Display this command's help...

## Static methods

### `getArgs()`
Get arguments of this command with values from the command line.

#### Parameters

* `array $argumentsFromCommandLine`
* `array $argsSpec`

#### Return type : `array`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `string $command`
* `array $args`
* `Thor\Cli\CliKernel $kernel`

<hr>

### `daemonStart()`
<hr>

### `daemonReset()`
<hr>

### `daemonRun()`
<hr>

### `daemonStop()`
<hr>

### `daemonStatus()`
<hr>

### `daemonKill()`
<hr>

### `getArgs()`
Get arguments of this command with values from the command line.

#### Parameters

* `array $argumentsFromCommandLine`
* `array $argsSpec`

#### Return type : `array`

<hr>

### `set()`
Set an argument of this command.

#### Parameters

* `string $arg`
* `string|bool $value = true`

<hr>

### `get()`
Get an argument of this command.

#### Parameters

* `string $arg`

#### Return type : `string|bool|null`

<hr>

### `error()`
Displays an error and stops the execution of the program.

#### Parameters

* `string $title`
* `string $message`
* `bool $displayUsage = false`
* `bool $displayHelp = false`

#### Return type : `never`

<hr>

### `usage()`
Display this command's usage.

Uses CliKernel->displayCommandUsage().

#### Parameters

* `?string $name = null`

<hr>

### `help()`
Display this command's help.

Uses CliKernel->displayCommandDescription().

#### Parameters

* `?string $name = null`

<hr>


