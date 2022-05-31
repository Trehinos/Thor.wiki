# Thor\Http\HttpKernel  

HttpKernel of Thor. It is by default instantiated with the `api.php` entry point.

## Implements:
Thor\KernelInterface, Thor\Executable



## Methods

| Name | Description |
|------|-------------|
|[__construct](#httpkernel__construct)||
|[create](#httpkernelcreate)|This function return a new kernel.|
|[createFromConfiguration](#httpkernelcreatefromconfiguration)|This static function returns a new HttpKernel with specified configuration.|
|[execute](#httpkernelexecute)|This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.|
|[guardHttp](#httpkernelguardhttp)|This function exit the program if PHP is run from Cli context.|
|[handle](#httpkernelhandle)|Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface.|




### HttpKernel::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### HttpKernel::create  

**Description**

```php
public static create (void)
```

This function return a new kernel. 

It loads the configuration files and use it to instantiate the Kernel. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### HttpKernel::createFromConfiguration  

**Description**

```php
public static createFromConfiguration (\Configuration $config)
```

This static function returns a new HttpKernel with specified configuration. 

 

**Parameters**

* `(\Configuration) $config`

**Return Values**

`static`




<hr />


### HttpKernel::execute  

**Description**

```php
final public execute (void)
```

This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### HttpKernel::guardHttp  

**Description**

```php
final public static guardHttp (void)
```

This function exit the program if PHP is run from Cli context. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### HttpKernel::handle  

**Description**

```php
public handle (void)
```

Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

