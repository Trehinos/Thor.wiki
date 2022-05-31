# WebKernel `class`

**Namespace** : `Thor\Web\WebKernel`

WebKernel of Thor...
## Static methods

* [create](#create)() : This function return a new kernel...
* [createFromConfiguration](#createFromConfiguration)() : This static function returns a new WebKernel with specified configuration...
* [guardHttp](#guardHttp)() : This function exit the program if PHP is run from Cli context...

## Public methods

* [__construct](#__construct)()
* [create](#create)() : This function return a new kernel...
* [createFromConfiguration](#createFromConfiguration)() : This static function returns a new WebKernel with specified configuration...
* [handle](#handle)() : Makes the WebServer handle the ServerRequestInterface and returns its Respo...
* [guardHttp](#guardHttp)() : This function exit the program if PHP is run from Cli context...
* [execute](#execute)() : This method executes the HttpKernel :
1...

## Protected methods

* [alterResponse](#alterResponse)()
* [alterRequest](#alterRequest)()

## Static methods

### `create()`
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

#### Return type : `static`

<hr>

### `createFromConfiguration()`
This static function returns a new WebKernel with specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `guardHttp()`
This function exit the program if PHP is run from Cli context.

<hr>


## Public methods

### `__construct()`
#### Parameters

* `Thor\Web\WebServer $webServer`

<hr>

### `create()`
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

#### Return type : `static`

<hr>

### `createFromConfiguration()`
This static function returns a new WebKernel with specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `handle()`
Makes the WebServer handle the ServerRequestInterface and returns its ResponseInterface.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $serverRequest`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `guardHttp()`
This function exit the program if PHP is run from Cli context.

<hr>

### `execute()`
This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.

<hr>


## Protected methods

### `alterResponse()`
#### Parameters

* `Thor\Http\Response\ResponseInterface $response`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `alterRequest()`
#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `Thor\Http\Request\ServerRequestInterface`

<hr>


