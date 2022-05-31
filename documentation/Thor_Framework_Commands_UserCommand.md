# UserCommand `final class`

**Namesepace** : `Thor\Framework\Commands\UserCommand`

This Command contains user management Thor-Api commands :
- user/create
- user/edit
- user/delete
- user/list

## Static methods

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

### function createUser : void
Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD

### function editUser : void
Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NEW_CLEAR_PASSWORD]

### function guardPid : 


#### Parameters

* ?string $pid

### function deleteUser : void
Thor\Framework user/delete -pid PID

### function listUsers : void
Thor\Framework user/list [-search SEARCH_STRING]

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


