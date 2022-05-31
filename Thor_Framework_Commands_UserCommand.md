# UserCommand `final class`

**Namesepace** : `Thor\Framework\Commands\UserCommand`

This Command contains user management Thor-Api commands :
- user/create
- user/edit
- user/delete
- user/list

## Static methods

* [getArgs](#getArgs)() : Get arguments of this command with values from the command line.


## Public methods

* [__construct](#__construct)() : 

* [createUser](#createUser)() : Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD

* [editUser](#editUser)() : Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NEW_CLEAR_PASSWORD]

* [guardPid](#guardPid)() : 

* [deleteUser](#deleteUser)() : Thor\Framework user/delete -pid PID

* [listUsers](#listUsers)() : Thor\Framework user/list [-search SEARCH_STRING]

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

### `createUser()`
Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD

#### Return type : `void`

### `editUser()`
Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NEW_CLEAR_PASSWORD]

#### Return type : `void`

### `guardPid()`


#### Parameters

* `?string $pid`

#### Return type : ``

### `deleteUser()`
Thor\Framework user/delete -pid PID

#### Return type : `void`

### `listUsers()`
Thor\Framework user/list [-search SEARCH_STRING]

#### Return type : `void`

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


