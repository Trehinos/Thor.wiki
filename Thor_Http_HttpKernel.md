# HttpKernel `class`

> **FQN** : `Thor\Http\HttpKernel`  
> **Implements** : [KernelInterface](Thor_KernelInterface), [Executable](Thor_Executable)  

  HttpKernel of Thor. It is by default instantiated with the `api.php` entry point.

## Summary

### Static methods

* [create](#create)() :  This function return a new kernel...
* [guardHttp](#guardHttp)() :  This function exit the program if PHP is run from Cli context...
* [createFromConfiguration](#createFromConfiguration)() :  This static function returns a new HttpKernel with specified configuration...

### Public methods

* [__construct](#__construct)()
* [execute](#execute)() :  This method executes the HttpKernel :  1...
* [handle](#handle)() :  Makes the HttpServer handle the ServerRequestInterface and returns its Res...

### Protected methods

* [alterResponse](#alterResponse)()
* [alterRequest](#alterRequest)()

## Details

### Static methods

#### `create()`
  This function return a new kernel.  
 It loads the configuration files and use it to instantiate the Kernel.

##### Return type : `static`

<hr>

#### `guardHttp()`
  This function exit the program if PHP is run from Cli context.

<hr>

#### `createFromConfiguration()`
  This static function returns a new HttpKernel with specified configuration.

##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

##### Return type : `static`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [HttpServer](Thor_Http_Server_HttpServer) `$server`

<hr>

#### `execute()`
  This method executes the HttpKernel :  1. Load a ServerRequestInterface from the globals,  2. Let the HttpServer handle it (security, controller, etc),  3. Uses the returned ResponseInterface to send the response.

<hr>

#### `handle()`
  Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$serverRequest`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


### Protected methods

#### `alterResponse()`
##### Parameters

* [ResponseInterface](Thor_Http_Response_ResponseInterface) `$response`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `alterRequest()`
##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface)

<hr>


