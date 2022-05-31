# CliKernel `final class`

**Namesepace** : `Thor\Cli\CliKernel`

This class is the Kernel launched by the `thor.php` entry point.

It is made to run the command defined in `thor/res/static/commands.yml` and specified in the command line.

## Static methods

### function executeBackgroundProgram()
Run the terminal command specified in the background.

An output file can be specified to catch echoes.

#### Parameters

* string $cmd
* ?string $outputFile = null

#### Return type

void### function isWindows()
Returns true if PHP is run by q Windows system, false otherwise.

#### Return type

bool### function create()


#### Return type

static### function guardCli()
This function exit the program if PHP is not run from Cli context.

#### Return type

void### function createFromConfiguration()
Construct a CliKernel with database and commands configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function executeCommand()
Run the Thor command specified in a terminal with its specified arguments values.

#### Parameters

* string $commandName
* array $args = []

#### Return type

void### function executeProgram()
Run the terminal command specified in a terminal.

#### Parameters

* string $cmd

#### Return type

void### function getArgs()


#### Return type

array
## Public methods

### function __construct()
Construct a CliKernel with database and commands configuration.

#### Parameters

* Thor\Configuration\Configuration $configuration

#### Return type

### function executeBackgroundProgram()
Run the terminal command specified in the background.

An output file can be specified to catch echoes.

#### Parameters

* string $cmd
* ?string $outputFile = null

#### Return type

void### function isWindows()
Returns true if PHP is run by q Windows system, false otherwise.

#### Return type

bool### function create()


#### Return type

static### function guardCli()
This function exit the program if PHP is not run from Cli context.

#### Return type

void### function createFromConfiguration()
Construct a CliKernel with database and commands configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function executeCommand()
Run the Thor command specified in a terminal with its specified arguments values.

#### Parameters

* string $commandName
* array $args = []

#### Return type

void### function executeProgram()
Run the terminal command specified in a terminal.

#### Parameters

* string $cmd

#### Return type

void### function execute()
Executes a command from the command line.

#### Return type

void### function getArgs()


#### Return type

array### function displayCommandDescription()
This method prints a command description in a terminal.

#### Parameters

* string $command
* string $description
* array $args = []

#### Return type

self### function displayCommandUsage()
This method prints a command usage in a terminal.

#### Parameters

* string $command
* array $args = []

#### Return type

self
## Public properties

### pdos:Thor\Database\PdoExtension\PdoCollection
### console:Thor\Cli\Console\Console
### commands:array

