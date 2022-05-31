# KernelInterface `interface`

**Namespace** : `Thor\KernelInterface`

Defines a Thor Kernel...
## Static methods

* [createFromConfiguration](#createFromConfiguration)() : This static function MUST return a new KernelInterface with specified confi...
* [create](#create)() : This function return a new KernelInterface with default configuration...

## Public methods

* [createFromConfiguration](#createFromConfiguration)() : This static function MUST return a new KernelInterface with specified confi...
* [create](#create)() : This function return a new KernelInterface with default configuration...
* [execute](#execute)() : Executes the process...

## Static methods

### `createFromConfiguration()`
This static function MUST return a new KernelInterface with specified configuration.

The implementation is responsible on how the $config array is used.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `create()`
This function return a new KernelInterface with default configuration.
It SHOULD load a configuration file and use it to instantiate the Kernel.

#### Return type : `static`

<hr>


## Public methods

### `createFromConfiguration()`
This static function MUST return a new KernelInterface with specified configuration.

The implementation is responsible on how the $config array is used.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `create()`
This function return a new KernelInterface with default configuration.
It SHOULD load a configuration file and use it to instantiate the Kernel.

#### Return type : `static`

<hr>

### `execute()`
Executes the process.

<hr>


