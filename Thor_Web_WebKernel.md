# WebKernel `class`

> **FQN** : `Thor\Web\WebKernel`  
> **Extends** : [HttpKernel](Thor_Http_HttpKernel)  
> **Implements** : [Executable](Thor_Executable), [KernelInterface](Thor_KernelInterface)  

  WebKernel of Thor. It is by default instantiated with the `index.php` entry point.  
 Works like the HttpKernel but with a WebServer instead of HttpServer.

## Summary

### Static methods

* [create](#create)() :  This function return a new kernel...
* [createFromConfiguration](#createFromConfiguration)() :  This static function returns a new WebKernel with specified configuration...

### Public methods

* [__construct](#__construct)()
* [handle](#handle)() :  Makes the WebServer handle the ServerRequestInterface and returns its Resp...

## Details

### Static methods

#### `create()`
  This function return a new kernel.  
 It loads the configuration files and use it to instantiate the Kernel.

##### Return type : `static`

<hr>

#### `createFromConfiguration()`
  This static function returns a new WebKernel with specified configuration.

##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

##### Return type : `static`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [WebServer](Thor_Web_WebServer) `$webServer`

<hr>

#### `handle()`
  Makes the WebServer handle the ServerRequestInterface and returns its ResponseInterface.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$serverRequest`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


