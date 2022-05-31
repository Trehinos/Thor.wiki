# CliKernel `final class`

**Namesepace** : `Thor\Cli\CliKernel`

This class is the Kernel launched by the `thor.php` entry point.  
  It is made to run the command defined in `thor/res/static/commands.yml` and specified in the command line.

## Static methods

* [executeBackgroundProgram](#executeBackgroundProgram)() : Run the terminal command specified in the background.  
  An output file can be specified to catch echoes.

* [isWindows](#isWindows)() : Returns true if PHP is run by q Windows system, false otherwise.

* [create](#create)() : 

* [guardCli](#guardCli)() : This function exit the program if PHP is not run from Cli context.

* [createFromConfiguration](#createFromConfiguration)() : Construct a CliKernel with database and commands configuration.

* [executeCommand](#executeCommand)() : Run the Thor command specified in a terminal with its specified arguments values.

* [executeProgram](#executeProgram)() : Run the terminal command specified in a terminal.

* [getArgs](#getArgs)() : 


## Public methods

* [__construct](#__construct)() : Construct a CliKernel with database and commands configuration.

* [executeBackgroundProgram](#executeBackgroundProgram)() : Run the terminal command specified in the background.  
  An output file can be specified to catch echoes.

* [isWindows](#isWindows)() : Returns true if PHP is run by q Windows system, false otherwise.

* [create](#create)() : 

* [guardCli](#guardCli)() : This function exit the program if PHP is not run from Cli context.

* [createFromConfiguration](#createFromConfiguration)() : Construct a CliKernel with database and commands configuration.

* [executeCommand](#executeCommand)() : Run the Thor command specified in a terminal with its specified arguments values.

* [executeProgram](#executeProgram)() : Run the terminal command specified in a terminal.

* [execute](#execute)() : Executes a command from the command line.

* [getArgs](#getArgs)() : 

* [displayCommandDescription](#displayCommandDescription)() : This method prints a command description in a terminal.

* [displayCommandUsage](#displayCommandUsage)() : This method prints a command usage in a terminal.


## Static methods

### `executeBackgroundProgram()`
Run the terminal command specified in the background.  
  An output file can be specified to catch echoes.

#### Parameters

* `string $cmd`
* `?string $outputFile = null`

#### Return type : `void`

### `isWindows()`
Returns true if PHP is run by q Windows system, false otherwise.

#### Return type : `bool`

### `create()`


#### Return type : `static`

### `guardCli()`
This function exit the program if PHP is not run from Cli context.

#### Return type : `void`

### `createFromConfiguration()`
Construct a CliKernel with database and commands configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

### `executeCommand()`
Run the Thor command specified in a terminal with its specified arguments values.

#### Parameters

* `string $commandName`
* `array $args = []`

#### Return type : `void`

### `executeProgram()`
Run the terminal command specified in a terminal.

#### Parameters

* `string $cmd`

#### Return type : `void`

### `getArgs()`


#### Return type : `array`


## Public methods

### `__construct()`
Construct a CliKernel with database and commands configuration.

#### Parameters

* `Thor\Configuration\Configuration $configuration`

#### Return type : ``

### `executeBackgroundProgram()`
Run the terminal command specified in the background.  
  An output file can be specified to catch echoes.

#### Parameters

* `string $cmd`
* `?string $outputFile = null`

#### Return type : `void`

### `isWindows()`
Returns true if PHP is run by q Windows system, false otherwise.

#### Return type : `bool`

### `create()`


#### Return type : `static`

### `guardCli()`
This function exit the program if PHP is not run from Cli context.

#### Return type : `void`

### `createFromConfiguration()`
Construct a CliKernel with database and commands configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

### `executeCommand()`
Run the Thor command specified in a terminal with its specified arguments values.

#### Parameters

* `string $commandName`
* `array $args = []`

#### Return type : `void`

### `executeProgram()`
Run the terminal command specified in a terminal.

#### Parameters

* `string $cmd`

#### Return type : `void`

### `execute()`
Executes a command from the command line.

#### Return type : `void`

### `getArgs()`


#### Return type : `array`

### `displayCommandDescription()`
This method prints a command description in a terminal.

#### Parameters

* `string $command`
* `string $description`
* `array $args = []`

#### Return type : `self`

### `displayCommandUsage()`
This method prints a command usage in a terminal.

#### Parameters

* `string $command`
* `array $args = []`

#### Return type : `self`


## Public properties

### `pdos:Thor\Database\PdoExtension\PdoCollection`
### `console:Thor\Cli\Console\Console`
### `commands:array`

