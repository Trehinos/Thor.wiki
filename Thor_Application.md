# Application `final class`

**Namesepace** : `Thor\Application`

Main class of the framework. It loads the global configuration, sets the logger level
and executes the kernel corresponding the calling entry point.

## Static methods

### function create()
Creates the application with the configuration.

#### Return type

static### function createFromConfiguration()
Creates the application with given configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function setLoggerLevel()
Sets the static logger level.

#### Parameters

* Thor\Debug\LogLevel $logLevel
* string $logPath

#### Return type

void### function getKernel()
Gets the kernel corresponding the $thor_kernel string.

#### Parameters

* ?string $thor_kernel = null

#### Return type

?Thor\KernelInterface
## Public methods

### function __construct()


#### Parameters

* ?Thor\KernelInterface $kernel = null

#### Return type

### function create()
Creates the application with the configuration.

#### Return type

static### function createFromConfiguration()
Creates the application with given configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function setLoggerLevel()
Sets the static logger level.

#### Parameters

* Thor\Debug\LogLevel $logLevel
* string $logPath

#### Return type

void### function getKernel()
Gets the kernel corresponding the $thor_kernel string.

#### Parameters

* ?string $thor_kernel = null

#### Return type

?Thor\KernelInterface### function execute()
Executes the kernel.

This function catches any Throwable not cached by a nested function to log it and displays it if

`Thor::isDev() === true`

#### Return type

void
