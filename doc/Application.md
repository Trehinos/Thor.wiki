# Thor\Application  

Main class of the framework. It loads the global configuration, sets the logger level
and executes the kernel corresponding the calling entry point.

## Implements:
Thor\KernelInterface, Thor\Executable



## Methods

| Name | Description |
|------|-------------|
|[__construct](#application__construct)||
|[create](#applicationcreate)|Creates the application with the configuration.|
|[createFromConfiguration](#applicationcreatefromconfiguration)|Creates the application with given configuration.|
|[execute](#applicationexecute)|Executes the kernel.|
|[getKernel](#applicationgetkernel)|Gets the kernel corresponding the $thor_kernel string.|
|[setLoggerLevel](#applicationsetloggerlevel)|Sets the static logger level.|




### Application::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Application::create  

**Description**

```php
public static create (void)
```

Creates the application with the configuration. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`static`




<hr />


### Application::createFromConfiguration  

**Description**

```php
public static createFromConfiguration (\ThorConfiguration $config)
```

Creates the application with given configuration. 

 

**Parameters**

* `(\ThorConfiguration) $config`

**Return Values**

`static`




<hr />


### Application::execute  

**Description**

```php
public execute (void)
```

Executes the kernel. 

This function catches any Throwable not cached by a nested function to log it and displays it if  
  
`Thor::isDev() === true` 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`




<hr />


### Application::getKernel  

**Description**

```php
public static getKernel (string|null $thor_kernel)
```

Gets the kernel corresponding the $thor_kernel string. 

 

**Parameters**

* `(string|null) $thor_kernel`

**Return Values**

`\KernelInterface|null`




<hr />


### Application::setLoggerLevel  

**Description**

```php
public static setLoggerLevel (\LogLevel $logLevel, string $logPath)
```

Sets the static logger level. 

 

**Parameters**

* `(\LogLevel) $logLevel`
* `(string) $logPath`

**Return Values**

`void`




<hr />

