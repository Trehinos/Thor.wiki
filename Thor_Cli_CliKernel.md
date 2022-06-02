# CliKernel `final class`

> **FQN** : `Thor\Cli\CliKernel`  
> **Implements** : [KernelInterface](Thor_KernelInterface), [Executable](Thor_Executable)  

  This class is the Kernel launched by the `thor.php` entry point.  
 It is made to run the command defined in `thor/res/static/commands.yml` and specified in the command line.

## Summary

### Public properties

* $pdos `:Thor\Database\PdoExtension\PdoCollection`
* $console `:Thor\Cli\Console\Console`
* $commands `:array`

### Static methods

* [executeBackgroundProgram](#executeBackgroundProgram)() :  Run the terminal command specified in the background...
* [isWindows](#isWindows)() :  Returns true if PHP is run by q Windows system, false otherwise...
* [create](#create)() :  This function return a new KernelInterface with default configuration...
* [guardCli](#guardCli)() :  This function exit the program if PHP is not run from Cli context...
* [createFromConfiguration](#createFromConfiguration)() :  Construct a CliKernel with database and commands configuration...
* [executeCommand](#executeCommand)() :  Run the Thor command specified in a terminal with its specified arguments ...
* [executeProgram](#executeProgram)() :  Run the terminal command specified in a terminal...
* [getArgs](#getArgs)()

### Public methods

* [__construct](#__construct)() :  Construct a CliKernel with database and commands configuration...
* [execute](#execute)() :  Executes a command from the command line...
* [displayCommandDescription](#displayCommandDescription)() :  This method prints a command description in a terminal...
* [displayCommandUsage](#displayCommandUsage)() :  This method prints a command usage in a terminal...

## Details

### Static methods

#### `executeBackgroundProgram()`
  Run the terminal command specified in the background.  
 An output file can be specified to catch echoes.

##### Parameters

* `string` `$cmd`
* `?string` `$outputFile = null`

<hr>

#### `isWindows()`
  Returns true if PHP is run by q Windows system, false otherwise.

##### Return type : `bool`

<hr>

#### `create()`
  This function return a new KernelInterface with default configuration.  It SHOULD load a configuration file and use it to instantiate the Kernel.

##### Return type : `static`

<hr>

#### `guardCli()`
  This function exit the program if PHP is not run from Cli context.

<hr>

#### `createFromConfiguration()`
  Construct a CliKernel with database and commands configuration.

##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

##### Return type : `static`

<hr>

#### `executeCommand()`
  Run the Thor command specified in a terminal with its specified arguments values.

##### Parameters

* `string` `$commandName`
* `array` `$args = []`

<hr>

#### `executeProgram()`
  Run the terminal command specified in a terminal.

##### Parameters

* `string` `$cmd`

<hr>

#### `getArgs()`
##### Return type : `array`

<hr>


### Public methods

#### `__construct()`
  Construct a CliKernel with database and commands configuration.

##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$configuration`

<hr>

#### `execute()`
  Executes a command from the command line.

<hr>

#### `displayCommandDescription()`
  This method prints a command description in a terminal.

##### Parameters

* `string` `$command`
* `string` `$description`
* `array` `$args = []`

##### Return type : `self`

<hr>

#### `displayCommandUsage()`
  This method prints a command usage in a terminal.

##### Parameters

* `string` `$command`
* `array` `$args = []`

##### Return type : `self`

<hr>


