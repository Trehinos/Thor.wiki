# UserCommand `final class`

**Namesepace** : `Thor\Framework\Commands\UserCommand`

This Command contains user management Thor-Api commands :
- user/create
- user/edit
- user/delete
- user/list

## Static methods

### function getArgs()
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

### function createUser()
Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD

#### Return type

void### function editUser()
Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NEW_CLEAR_PASSWORD]

#### Return type

void### function guardPid()


#### Parameters

* ?string $pid

#### Return type

### function deleteUser()
Thor\Framework user/delete -pid PID

#### Return type

void### function listUsers()
Thor\Framework user/list [-search SEARCH_STRING]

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
