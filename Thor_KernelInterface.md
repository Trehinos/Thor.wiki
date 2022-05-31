# KernelInterface `interface`

**Namesepace** : `Thor\KernelInterface`

Defines a Thor Kernel.

## Static methods

### function createFromConfiguration()
This static function MUST return a new KernelInterface with specified configuration.

The implementation is responsible on how the $config array is used.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function create()
This function return a new KernelInterface with default configuration.
It SHOULD load a configuration file and use it to instantiate the Kernel.

#### Return type

static
## Public methods

### function createFromConfiguration()
This static function MUST return a new KernelInterface with specified configuration.

The implementation is responsible on how the $config array is used.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function create()
This function return a new KernelInterface with default configuration.
It SHOULD load a configuration file and use it to instantiate the Kernel.

#### Return type

static### function execute()
Executes the process.

#### Return type

void
