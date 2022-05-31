# HttpKernel `class`

**Namesepace** : `Thor\Http\HttpKernel`

HttpKernel of Thor. It is by default instantiated with the `api.php` entry point.

## Static methods

* [create](#create)() : This function return a new kernel.  
  It loads the configuration files and use it to instantiate the Kernel.

* [guardHttp](#guardHttp)() : This function exit the program if PHP is run from Cli context.

* [createFromConfiguration](#createFromConfiguration)() : This static function returns a new HttpKernel with specified configuration.


## Public methods

* [__construct](#__construct)() : 

* [create](#create)() : This function return a new kernel.  
  It loads the configuration files and use it to instantiate the Kernel.

* [guardHttp](#guardHttp)() : This function exit the program if PHP is run from Cli context.

* [createFromConfiguration](#createFromConfiguration)() : This static function returns a new HttpKernel with specified configuration.

* [execute](#execute)() : This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.

* [handle](#handle)() : Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface.


## Protected methods

* [alterResponse](#alterResponse)() : 

* [alterRequest](#alterRequest)() : 


## Static methods

### `create()`
This function return a new kernel.  
  It loads the configuration files and use it to instantiate the Kernel.

#### Return type : `static`

### `guardHttp()`
This function exit the program if PHP is run from Cli context.

#### Return type : `void`

### `createFromConfiguration()`
This static function returns a new HttpKernel with specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`


## Public methods

### `__construct()`


#### Parameters

* `Thor\Http\Server\HttpServer $server`

#### Return type : ``

### `create()`
This function return a new kernel.  
  It loads the configuration files and use it to instantiate the Kernel.

#### Return type : `static`

### `guardHttp()`
This function exit the program if PHP is run from Cli context.

#### Return type : `void`

### `createFromConfiguration()`
This static function returns a new HttpKernel with specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

### `execute()`
This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.

#### Return type : `void`

### `handle()`
Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $serverRequest`

#### Return type : `Thor\Http\Response\ResponseInterface`


## Protected methods

### `alterResponse()`


#### Parameters

* `Thor\Http\Response\ResponseInterface $response`

#### Return type : `Thor\Http\Response\ResponseInterface`

### `alterRequest()`


#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Request\ServerRequestInterface`


