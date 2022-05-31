# CliKernel `final class`

**Namesepace** : `Thor\Cli\CliKernel`

This class is the Kernel launched by the `thor.php` entry point.

It is made to run the command defined in `thor/res/static/commands.yml` and specified in the command line.

## Static methods

### function executeBackgroundProgram : void
Run the terminal command specified in the background.

An output file can be specified to catch echoes.

#### Parameters

* string $cmd
* ?string $outputFile = null

### function isWindows : bool
Returns true if PHP is run by q Windows system, false otherwise.

### function create : static


### function guardCli : void
This function exit the program if PHP is not run from Cli context.

### function createFromConfiguration : static
Construct a CliKernel with database and commands configuration.

#### Parameters

* Thor\Configuration\Configuration $config

### function executeCommand : void
Run the Thor command specified in a terminal with its specified arguments values.

#### Parameters

* string $commandName
* array $args = []

### function executeProgram : void
Run the terminal command specified in a terminal.

#### Parameters

* string $cmd

### function getArgs : array



## Public methods

### function __construct : 
Construct a CliKernel with database and commands configuration.

#### Parameters

* Thor\Configuration\Configuration $configuration

### function executeBackgroundProgram : void
Run the terminal command specified in the background.

An output file can be specified to catch echoes.

#### Parameters

* string $cmd
* ?string $outputFile = null

### function isWindows : bool
Returns true if PHP is run by q Windows system, false otherwise.

### function create : static


### function guardCli : void
This function exit the program if PHP is not run from Cli context.

### function createFromConfiguration : static
Construct a CliKernel with database and commands configuration.

#### Parameters

* Thor\Configuration\Configuration $config

### function executeCommand : void
Run the Thor command specified in a terminal with its specified arguments values.

#### Parameters

* string $commandName
* array $args = []

### function executeProgram : void
Run the terminal command specified in a terminal.

#### Parameters

* string $cmd

### function execute : void
Executes a command from the command line.

### function getArgs : array


### function displayCommandDescription : self
This method prints a command description in a terminal.

#### Parameters

* string $command
* string $description
* array $args = []

### function displayCommandUsage : self
This method prints a command usage in a terminal.

#### Parameters

* string $command
* array $args = []


## Public properties

### pdos:Thor\Database\PdoExtension\PdoCollection
### console:Thor\Cli\Console\Console
### commands:array

