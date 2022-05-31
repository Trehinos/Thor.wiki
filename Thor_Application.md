# Application `final class`

**Namespace** : `Thor\Application`

Main class of the framework...
## Static methods

* [create](#create)() : Creates the application with the configuration...
* [createFromConfiguration](#createFromConfiguration)() : Creates the application with given configuration...
* [setLoggerLevel](#setLoggerLevel)() : Sets the static logger level...
* [getKernel](#getKernel)() : Gets the kernel corresponding the $thor_kernel string...

## Public methods

* [__construct](#__construct)()
* [create](#create)() : Creates the application with the configuration...
* [createFromConfiguration](#createFromConfiguration)() : Creates the application with given configuration...
* [setLoggerLevel](#setLoggerLevel)() : Sets the static logger level...
* [getKernel](#getKernel)() : Gets the kernel corresponding the $thor_kernel string...
* [execute](#execute)() : Executes the kernel...

## Static methods

### `create()`
Creates the application with the configuration.

#### Return type : `static`

<hr>

### `createFromConfiguration()`
Creates the application with given configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `setLoggerLevel()`
Sets the static logger level.

#### Parameters

* `Thor\Debug\LogLevel $logLevel`
* `string $logPath`

<hr>

### `getKernel()`
Gets the kernel corresponding the $thor_kernel string.

#### Parameters

* `?string $thor_kernel = null`

#### Return type : `?Thor\KernelInterface`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `?Thor\KernelInterface $kernel = null`

<hr>

### `create()`
Creates the application with the configuration.

#### Return type : `static`

<hr>

### `createFromConfiguration()`
Creates the application with given configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `setLoggerLevel()`
Sets the static logger level.

#### Parameters

* `Thor\Debug\LogLevel $logLevel`
* `string $logPath`

<hr>

### `getKernel()`
Gets the kernel corresponding the $thor_kernel string.

#### Parameters

* `?string $thor_kernel = null`

#### Return type : `?Thor\KernelInterface`

<hr>

### `execute()`
Executes the kernel.

This function catches any Throwable not cached by a nested function to log it and displays it if

`Thor::isDev() === true`

<hr>


