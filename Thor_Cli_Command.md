# Command `abstract class`

**Namesepace** : `Thor\Cli\Command`

Base class for any Thor command.

The command MUST extends this class and be defined in ``thor/res/static/commands.yml`.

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
Construct a new Command in a CliKernel.

#### Parameters

* string $name
* array $args
* Thor\Cli\CliKernel $cli

#### Return type

### function getArgs()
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
