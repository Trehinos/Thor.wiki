# Application `final class`

**Namesepace** : `Thor\Application`

Main class of the framework. It loads the global configuration, sets the logger level
and executes the kernel corresponding the calling entry point.

## Static methods

### function create : static
Creates the application with the configuration.

### function createFromConfiguration : static
Creates the application with given configuration.

#### Parameters

* Thor\Configuration\Configuration $config

### function setLoggerLevel : void
Sets the static logger level.

#### Parameters

* Thor\Debug\LogLevel $logLevel
* string $logPath

### function getKernel : ?Thor\KernelInterface
Gets the kernel corresponding the $thor_kernel string.

#### Parameters

* ?string $thor_kernel = null


## Public methods

### function __construct : 


#### Parameters

* ?Thor\KernelInterface $kernel = null

### function create : static
Creates the application with the configuration.

### function createFromConfiguration : static
Creates the application with given configuration.

#### Parameters

* Thor\Configuration\Configuration $config

### function setLoggerLevel : void
Sets the static logger level.

#### Parameters

* Thor\Debug\LogLevel $logLevel
* string $logPath

### function getKernel : ?Thor\KernelInterface
Gets the kernel corresponding the $thor_kernel string.

#### Parameters

* ?string $thor_kernel = null

### function execute : void
Executes the kernel.

This function catches any Throwable not cached by a nested function to log it and displays it if

`Thor::isDev() === true`


