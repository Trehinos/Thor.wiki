# Command `abstract class`

**Namesepace** : `Thor\Cli\Command`

Base class for any Thor command.  
  The command MUST extends this class and be defined in ``thor/res/static/commands.yml`.

## Static methods

* [getArgs](#getArgs)() : Get arguments of this command with values from the command line.


## Public methods

* [__construct](#__construct)() : Construct a new Command in a CliKernel.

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
Construct a new Command in a CliKernel.

#### Parameters

* `string $name`
* `array $args`
* `Thor\Cli\CliKernel $cli`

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


