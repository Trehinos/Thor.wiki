# Thor\KernelInterface  

Defines a Thor Kernel.

## Implements:
Thor\Executable



## Methods

| Name | Description |
|------|-------------|
|[create](#kernelinterfacecreate)|This function return a new KernelInterface with default configuration.|
|[createFromConfiguration](#kernelinterfacecreatefromconfiguration)|This static function MUST return a new KernelInterface with specified configuration.|
|[execute](#kernelinterfaceexecute)|Executes the process.|




### KernelInterface::create  

**Description**

```php
public static create (void)
```

This function return a new KernelInterface with default configuration. 

It SHOULD load a configuration file and use it to instantiate the Kernel. 

**Parameters**

`This function has no parameters.`

**Return Values**

`static`




<hr />


### KernelInterface::createFromConfiguration  

**Description**

```php
public static createFromConfiguration (\Configuration $config)
```

This static function MUST return a new KernelInterface with specified configuration. 

The implementation is responsible on how the $config array is used. 

**Parameters**

* `(\Configuration) $config`

**Return Values**

`static`




<hr />


### KernelInterface::execute  

**Description**

```php
public execute (void)
```

Executes the process. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`




<hr />

