# Application `final class`

**Namesepace** : `Thor\Application`

Main class of the framework. It loads the global configuration, sets the logger level
and executes the kernel corresponding the calling entry point.

## Static methods

* [create](#create)() : Creates the application with the configuration.

* [createFromConfiguration](#createFromConfiguration)() : Creates the application with given configuration.

* [setLoggerLevel](#setLoggerLevel)() : Sets the static logger level.

* [getKernel](#getKernel)() : Gets the kernel corresponding the $thor_kernel string.


## Public methods

* [__construct](#__construct)() : 

* [create](#create)() : Creates the application with the configuration.

* [createFromConfiguration](#createFromConfiguration)() : Creates the application with given configuration.

* [setLoggerLevel](#setLoggerLevel)() : Sets the static logger level.

* [getKernel](#getKernel)() : Gets the kernel corresponding the $thor_kernel string.

* [execute](#execute)() : Executes the kernel.  
  This function catches any Throwable not cached by a nested function to log it and displays it if  
  `Thor::isDev() === true`


## Static methods

### `create()`
Creates the application with the configuration.

#### Return type : `static`

### `createFromConfiguration()`
Creates the application with given configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

### `setLoggerLevel()`
Sets the static logger level.

#### Parameters

* `Thor\Debug\LogLevel $logLevel`
* `string $logPath`

#### Return type : `void`

### `getKernel()`
Gets the kernel corresponding the $thor_kernel string.

#### Parameters

* `?string $thor_kernel = null`

#### Return type : `?Thor\KernelInterface`


## Public methods

### `__construct()`


#### Parameters

* `?Thor\KernelInterface $kernel = null`

#### Return type : ``

### `create()`
Creates the application with the configuration.

#### Return type : `static`

### `createFromConfiguration()`
Creates the application with given configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

### `setLoggerLevel()`
Sets the static logger level.

#### Parameters

* `Thor\Debug\LogLevel $logLevel`
* `string $logPath`

#### Return type : `void`

### `getKernel()`
Gets the kernel corresponding the $thor_kernel string.

#### Parameters

* `?string $thor_kernel = null`

#### Return type : `?Thor\KernelInterface`

### `execute()`
Executes the kernel.  
  This function catches any Throwable not cached by a nested function to log it and displays it if  
  `Thor::isDev() === true`

#### Return type : `void`


