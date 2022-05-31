# Thor\Cli\CliKernel  

This class is the Kernel launched by the `thor.php` entry point.

It is made to run the command defined in `thor/res/static/commands.yml` and specified in the command line.  

## Implements:
Thor\KernelInterface, Thor\Executable



## Methods

| Name | Description |
|------|-------------|
|[__construct](#clikernel__construct)|Construct a CliKernel with database and commands configuration.|
|[create](#clikernelcreate)||
|[createFromConfiguration](#clikernelcreatefromconfiguration)|Construct a CliKernel with database and commands configuration.|
|[displayCommandDescription](#clikerneldisplaycommanddescription)|This method prints a command description in a terminal.|
|[displayCommandUsage](#clikerneldisplaycommandusage)|This method prints a command usage in a terminal.|
|[execute](#clikernelexecute)|Executes a command from the command line.|
|[executeBackgroundProgram](#clikernelexecutebackgroundprogram)|Run the terminal command specified in the background.|
|[executeCommand](#clikernelexecutecommand)|Run the Thor command specified in a terminal with its specified arguments values.|
|[executeProgram](#clikernelexecuteprogram)|Run the terminal command specified in a terminal.|
|[getArgs](#clikernelgetargs)||
|[guardCli](#clikernelguardcli)|This function exit the program if PHP is not run from Cli context.|
|[isWindows](#clikerneliswindows)|Returns true if PHP is run by q Windows system, false otherwise.|




### CliKernel::__construct  

**Description**

```php
public __construct (\Configuration $configuration)
```

Construct a CliKernel with database and commands configuration. 

 

**Parameters**

* `(\Configuration) $configuration`
: ['database' => 'array', 'commands' => 'array']  

**Return Values**

`void`


<hr />


### CliKernel::create  

**Description**

```php
 create (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### CliKernel::createFromConfiguration  

**Description**

```php
public static createFromConfiguration (\Configuration $config)
```

Construct a CliKernel with database and commands configuration. 

 

**Parameters**

* `(\Configuration) $config`
: ['database' => 'array', 'commands' => 'array']  

**Return Values**

`\CliKernel`




<hr />


### CliKernel::displayCommandDescription  

**Description**

```php
public displayCommandDescription (string $command, string $description, array $args)
```

This method prints a command description in a terminal. 

 

**Parameters**

* `(string) $command`
* `(string) $description`
* `(array) $args`

**Return Values**

`$this`




<hr />


### CliKernel::displayCommandUsage  

**Description**

```php
public displayCommandUsage (string $command, array $args)
```

This method prints a command usage in a terminal. 

 

**Parameters**

* `(string) $command`
* `(array) $args`

**Return Values**

`$this`




<hr />


### CliKernel::execute  

**Description**

```php
public execute (void)
```

Executes a command from the command line. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`




<hr />


### CliKernel::executeBackgroundProgram  

**Description**

```php
public static executeBackgroundProgram (string $cmd, string|null $outputFile)
```

Run the terminal command specified in the background. 

An output file can be specified to catch echoes. 

**Parameters**

* `(string) $cmd`
* `(string|null) $outputFile`

**Return Values**

`void`




<hr />


### CliKernel::executeCommand  

**Description**

```php
public static executeCommand (string $commandName, array $args)
```

Run the Thor command specified in a terminal with its specified arguments values. 

 

**Parameters**

* `(string) $commandName`
* `(array) $args`

**Return Values**

`void`




<hr />


### CliKernel::executeProgram  

**Description**

```php
public static executeProgram (string $cmd)
```

Run the terminal command specified in a terminal. 

 

**Parameters**

* `(string) $cmd`

**Return Values**

`void`




<hr />


### CliKernel::getArgs  

**Description**

```php
 getArgs (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### CliKernel::guardCli  

**Description**

```php
public static guardCli (void)
```

This function exit the program if PHP is not run from Cli context. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`




<hr />


### CliKernel::isWindows  

**Description**

```php
public static isWindows (void)
```

Returns true if PHP is run by q Windows system, false otherwise. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />

