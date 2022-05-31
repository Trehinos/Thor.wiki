# WebKernel `class`

**Namesepace** : `Thor\Web\WebKernel`

WebKernel of Thor. It is by default instantiated with the `index.php` entry point.  
  Works like the HttpKernel but with a WebServer instead of HttpServer.

## Static methods

* [create](#create)() : This function return a new kernel.  
  It loads the configuration files and use it to instantiate the Kernel.

* [createFromConfiguration](#createFromConfiguration)() : This static function returns a new WebKernel with specified configuration.

* [guardHttp](#guardHttp)() : This function exit the program if PHP is run from Cli context.


## Public methods

* [__construct](#__construct)() : 

* [create](#create)() : This function return a new kernel.  
  It loads the configuration files and use it to instantiate the Kernel.

* [createFromConfiguration](#createFromConfiguration)() : This static function returns a new WebKernel with specified configuration.

* [handle](#handle)() : Makes the WebServer handle the ServerRequestInterface and returns its ResponseInterface.

* [guardHttp](#guardHttp)() : This function exit the program if PHP is run from Cli context.

* [execute](#execute)() : This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.


## Protected methods

* [alterResponse](#alterResponse)() : 

* [alterRequest](#alterRequest)() : 


## Static methods

### `create()`
This function return a new kernel.  
  It loads the configuration files and use it to instantiate the Kernel.

#### Return type : `static`

### `createFromConfiguration()`
This static function returns a new WebKernel with specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

### `guardHttp()`
This function exit the program if PHP is run from Cli context.

#### Return type : `void`


## Public methods

### `__construct()`


#### Parameters

* `Thor\Web\WebServer $webServer`

#### Return type : ``

### `create()`
This function return a new kernel.  
  It loads the configuration files and use it to instantiate the Kernel.

#### Return type : `static`

### `createFromConfiguration()`
This static function returns a new WebKernel with specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

### `handle()`
Makes the WebServer handle the ServerRequestInterface and returns its ResponseInterface.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $serverRequest`

#### Return type : `Thor\Http\Response\ResponseInterface`

### `guardHttp()`
This function exit the program if PHP is run from Cli context.

#### Return type : `void`

### `execute()`
This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.

#### Return type : `void`


## Protected methods

### `alterResponse()`


#### Parameters

* `Thor\Http\Response\ResponseInterface $response`

#### Return type : `Thor\Http\Response\ResponseInterface`

### `alterRequest()`


#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Request\ServerRequestInterface`


