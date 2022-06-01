# KernelInterface `interface`

> **Implements** : [Executable](Thor_Executable)  
> **Namespace** : `Thor\KernelInterface`

Defines a Thor Kernel.

## Static methods

* [createFromConfiguration](#createFromConfiguration)() : This static function MUST return a new KernelInterface with specified confi...
* [create](#create)() : This function return a new KernelInterface with default configuration...

## Static methods

### `createFromConfiguration()`
This static function MUST return a new KernelInterface with specified configuration.

The implementation is responsible on how the $config array is used.

#### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

#### Return type : `static`

<hr>

### `create()`
This function return a new KernelInterface with default configuration.
It SHOULD load a configuration file and use it to instantiate the Kernel.

#### Return type : `static`

<hr>


