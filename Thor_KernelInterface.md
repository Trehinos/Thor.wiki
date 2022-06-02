# KernelInterface `interface`

> **FQN** : `Thor\KernelInterface`  
> **Implements** : [Executable](Thor_Executable)  

  Defines a Thor Kernel.

## Summary

### Static methods

* [createFromConfiguration](#createFromConfiguration)() :  This static function MUST return a new KernelInterface with specified conf...
* [create](#create)() :  This function return a new KernelInterface with default configuration...

## Details

### Static methods

#### `createFromConfiguration()`
  This static function MUST return a new KernelInterface with specified configuration.  
 The implementation is responsible on how the $config array is used.

##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

##### Return type : `static`

<hr>

#### `create()`
  This function return a new KernelInterface with default configuration.  It SHOULD load a configuration file and use it to instantiate the Kernel.

##### Return type : `static`

<hr>


