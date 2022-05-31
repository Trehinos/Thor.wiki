# KernelInterface `interface`

**Namesepace** : `Thor\KernelInterface`

Defines a Thor Kernel.

## Static methods

* [createFromConfiguration](#createFromConfiguration)() : This static function MUST return a new KernelInterface with specified configuration.    
    
The implementation is responsible on how the $config array is used.

* [create](#create)() : This function return a new KernelInterface with default configuration.    
It SHOULD load a configuration file and use it to instantiate the Kernel.


## Public methods

* [createFromConfiguration](#createFromConfiguration)() : This static function MUST return a new KernelInterface with specified configuration.    
    
The implementation is responsible on how the $config array is used.

* [create](#create)() : This function return a new KernelInterface with default configuration.    
It SHOULD load a configuration file and use it to instantiate the Kernel.

* [execute](#execute)() : Executes the process.


## Static methods

### createFromConfiguration()
This static function MUST return a new KernelInterface with specified configuration.    
    
The implementation is responsible on how the $config array is used.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static

### create()
This function return a new KernelInterface with default configuration.    
It SHOULD load a configuration file and use it to instantiate the Kernel.

#### Return type

static


## Public methods

### createFromConfiguration()
This static function MUST return a new KernelInterface with specified configuration.    
    
The implementation is responsible on how the $config array is used.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static

### create()
This function return a new KernelInterface with default configuration.    
It SHOULD load a configuration file and use it to instantiate the Kernel.

#### Return type

static

### execute()
Executes the process.

#### Return type

void


