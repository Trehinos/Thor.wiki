# Repl `final class`

**Namespace** : `Thor\Cli\Repl`

## Static methods

* [getArgs](#getArgs)() : Get arguments of this command with values from the command line...

## Public methods

* [__construct](#__construct)()
* [repl](#repl)()
* [read](#read)()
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

### `repl()`
<hr>

### `read()`
#### Return type : `string`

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


## Public properties

### `prompt:string`

