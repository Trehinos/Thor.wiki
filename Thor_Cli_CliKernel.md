# CliKernel `final class`

**Namespace** : `Thor\Cli\CliKernel`

This class is the Kernel launched by the `thor...
## Static methods

* [executeBackgroundProgram](#executeBackgroundProgram)() : Run the terminal command specified in the background...
* [isWindows](#isWindows)() : Returns true if PHP is run by q Windows system, false otherwise...
* [create](#create)()
* [guardCli](#guardCli)() : This function exit the program if PHP is not run from Cli context...
* [createFromConfiguration](#createFromConfiguration)() : Construct a CliKernel with database and commands configuration...
* [executeCommand](#executeCommand)() : Run the Thor command specified in a terminal with its specified arguments v...
* [executeProgram](#executeProgram)() : Run the terminal command specified in a terminal...
* [getArgs](#getArgs)()

## Public methods

* [__construct](#__construct)() : Construct a CliKernel with database and commands configuration...
* [executeBackgroundProgram](#executeBackgroundProgram)() : Run the terminal command specified in the background...
* [isWindows](#isWindows)() : Returns true if PHP is run by q Windows system, false otherwise...
* [create](#create)()
* [guardCli](#guardCli)() : This function exit the program if PHP is not run from Cli context...
* [createFromConfiguration](#createFromConfiguration)() : Construct a CliKernel with database and commands configuration...
* [executeCommand](#executeCommand)() : Run the Thor command specified in a terminal with its specified arguments v...
* [executeProgram](#executeProgram)() : Run the terminal command specified in a terminal...
* [execute](#execute)() : Executes a command from the command line...
* [getArgs](#getArgs)()
* [displayCommandDescription](#displayCommandDescription)() : This method prints a command description in a terminal...
* [displayCommandUsage](#displayCommandUsage)() : This method prints a command usage in a terminal...

## Static methods

### `executeBackgroundProgram()`
Run the terminal command specified in the background.

An output file can be specified to catch echoes.

#### Parameters

* `string $cmd`
* `?string $outputFile = null`

<hr>

### `isWindows()`
Returns true if PHP is run by q Windows system, false otherwise.

#### Return type : `bool`

<hr>

### `create()`
#### Return type : `static`

<hr>

### `guardCli()`
This function exit the program if PHP is not run from Cli context.

<hr>

### `createFromConfiguration()`
Construct a CliKernel with database and commands configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `executeCommand()`
Run the Thor command specified in a terminal with its specified arguments values.

#### Parameters

* `string $commandName`
* `array $args = []`

<hr>

### `executeProgram()`
Run the terminal command specified in a terminal.

#### Parameters

* `string $cmd`

<hr>

### `getArgs()`
#### Return type : `array`

<hr>


## Public methods

### `__construct()`
Construct a CliKernel with database and commands configuration.

#### Parameters

* `Thor\Configuration\Configuration $configuration`

<hr>

### `executeBackgroundProgram()`
Run the terminal command specified in the background.

An output file can be specified to catch echoes.

#### Parameters

* `string $cmd`
* `?string $outputFile = null`

<hr>

### `isWindows()`
Returns true if PHP is run by q Windows system, false otherwise.

#### Return type : `bool`

<hr>

### `create()`
#### Return type : `static`

<hr>

### `guardCli()`
This function exit the program if PHP is not run from Cli context.

<hr>

### `createFromConfiguration()`
Construct a CliKernel with database and commands configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `executeCommand()`
Run the Thor command specified in a terminal with its specified arguments values.

#### Parameters

* `string $commandName`
* `array $args = []`

<hr>

### `executeProgram()`
Run the terminal command specified in a terminal.

#### Parameters

* `string $cmd`

<hr>

### `execute()`
Executes a command from the command line.

<hr>

### `getArgs()`
#### Return type : `array`

<hr>

### `displayCommandDescription()`
This method prints a command description in a terminal.

#### Parameters

* `string $command`
* `string $description`
* `array $args = []`

#### Return type : `self`

<hr>

### `displayCommandUsage()`
This method prints a command usage in a terminal.

#### Parameters

* `string $command`
* `array $args = []`

#### Return type : `self`

<hr>


## Public properties

### `pdos:Thor\Database\PdoExtension\PdoCollection`
### `console:Thor\Cli\Console\Console`
### `commands:array`

