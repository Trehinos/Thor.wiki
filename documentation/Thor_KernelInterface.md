# KernelInterface `interface`

**Namesepace** : `Thor\KernelInterface`

Defines a Thor Kernel.

## Static methods

### function createFromConfiguration : static
This static function MUST return a new KernelInterface with specified configuration.

The implementation is responsible on how the $config array is used.

#### Parameters

* Thor\Configuration\Configuration $config

### function create : static
This function return a new KernelInterface with default configuration.
It SHOULD load a configuration file and use it to instantiate the Kernel.


## Public methods

### function createFromConfiguration : static
This static function MUST return a new KernelInterface with specified configuration.

The implementation is responsible on how the $config array is used.

#### Parameters

* Thor\Configuration\Configuration $config

### function create : static
This function return a new KernelInterface with default configuration.
It SHOULD load a configuration file and use it to instantiate the Kernel.

### function execute : void
Executes the process.


