# UserCommand `final class`

**Namespace** : `Thor\Framework\Commands\UserCommand`

...
## Static methods

* [getArgs](#getArgs)() : Get arguments of this command with values from the command line...

## Public methods

* [__construct](#__construct)()
* [createUser](#createUser)() : ...
* [editUser](#editUser)() : ...
* [guardPid](#guardPid)()
* [deleteUser](#deleteUser)() : ...
* [listUsers](#listUsers)() : ...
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

### `createUser()`
Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD

<hr>

### `editUser()`
Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NEW_CLEAR_PASSWORD]

<hr>

### `guardPid()`
#### Parameters

* `?string $pid`

<hr>

### `deleteUser()`
Thor\Framework user/delete -pid PID

<hr>

### `listUsers()`
Thor\Framework user/list [-search SEARCH_STRING]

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


