# Application `final class`

> **FQN** : `Thor\Application`  
> **Implements** : [KernelInterface](Thor_KernelInterface), [Executable](Thor_Executable)  

  Main class of the framework. It loads the global configuration, sets the logger level  and executes the kernel corresponding the calling entry point.

## Summary

### Static methods

* [create](#create)() :  Creates the application with the configuration...
* [createFromConfiguration](#createFromConfiguration)() :  Creates the application with given configuration...
* [setLoggerLevel](#setLoggerLevel)() :  Sets the static logger level...
* [getKernel](#getKernel)() :  Gets the kernel corresponding the $thor_kernel string...

### Public methods

* [__construct](#__construct)()
* [execute](#execute)() :  Executes the kernel...

## Details

### Static methods

#### `create()`
  Creates the application with the configuration.

##### Return type : `static`

<hr>

#### `createFromConfiguration()`
  Creates the application with given configuration.

##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

##### Return type : `static`

<hr>

#### `setLoggerLevel()`
  Sets the static logger level.

##### Parameters

* [LogLevel](Thor_Debug_LogLevel) `$logLevel`
* `string` `$logPath`

<hr>

#### `getKernel()`
  Gets the kernel corresponding the $thor_kernel string.

##### Parameters

* `?string` `$thor_kernel = null`

##### Return type : [KernelInterface](Thor_KernelInterface)

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [KernelInterface](Thor_KernelInterface) `$kernel = null`

<hr>

#### `execute()`
  Executes the kernel.  
 This function catches any Throwable not cached by a nested function to log it and displays it if  
 `Thor::isDev() === true`

<hr>


