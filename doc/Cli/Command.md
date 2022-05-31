# Thor\Cli\Command  

Base class for any Thor command.

The command MUST extends this class and be defined in ``thor/res/static/commands.yml`.  





## Methods

| Name | Description |
|------|-------------|
|[__construct](#command__construct)|Construct a new Command in a CliKernel.|
|[error](#commanderror)|Displays an error and stops the execution of the program.|
|[get](#commandget)|Get an argument of this command.|
|[getArgs](#commandgetargs)|Get arguments of this command with values from the command line.|
|[help](#commandhelp)|Display this command's help.|
|[set](#commandset)|Set an argument of this command.|
|[usage](#commandusage)|Display this command's usage.|




### Command::__construct  

**Description**

```php
public __construct (string $name, array $args, \CliKernel $cli)
```

Construct a new Command in a CliKernel. 

 

**Parameters**

* `(string) $name`
* `(array) $args`
* `(\CliKernel) $cli`

**Return Values**

`void`


<hr />


### Command::error  

**Description**

```php
public error (string $title, string $message, bool $displayUsage, bool $displayHelp)
```

Displays an error and stops the execution of the program. 

 

**Parameters**

* `(string) $title`
* `(string) $message`
* `(bool) $displayUsage`
* `(bool) $displayHelp`

**Return Values**

`never`




<hr />


### Command::get  

**Description**

```php
public get (string $arg)
```

Get an argument of this command. 

 

**Parameters**

* `(string) $arg`

**Return Values**

`string|bool|null`




<hr />


### Command::getArgs  

**Description**

```php
public static getArgs (array $argumentsFromCommandLine, array $argsSpec)
```

Get arguments of this command with values from the command line. 

 

**Parameters**

* `(array) $argumentsFromCommandLine`
* `(array) $argsSpec`

**Return Values**

`array`




<hr />


### Command::help  

**Description**

```php
public help (string|null $name)
```

Display this command's help. 

Uses CliKernel->displayCommandDescription(). 

**Parameters**

* `(string|null) $name`

**Return Values**

`void`




<hr />


### Command::set  

**Description**

```php
public set (string $arg, string|bool $value)
```

Set an argument of this command. 

 

**Parameters**

* `(string) $arg`
* `(string|bool) $value`

**Return Values**

`void`




<hr />


### Command::usage  

**Description**

```php
public usage (string|null $name)
```

Display this command's usage. 

Uses CliKernel->displayCommandUsage(). 

**Parameters**

* `(string|null) $name`

**Return Values**

`void`




<hr />

