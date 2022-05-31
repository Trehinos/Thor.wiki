# HttpKernel `class`

**Namespace** : `Thor\Http\HttpKernel`

HttpKernel of Thor...
## Static methods

* [create](#create)() : This function return a new kernel...
* [guardHttp](#guardHttp)() : This function exit the program if PHP is run from Cli context...
* [createFromConfiguration](#createFromConfiguration)() : This static function returns a new HttpKernel with specified configuration...

## Public methods

* [__construct](#__construct)()
* [create](#create)() : This function return a new kernel...
* [guardHttp](#guardHttp)() : This function exit the program if PHP is run from Cli context...
* [createFromConfiguration](#createFromConfiguration)() : This static function returns a new HttpKernel with specified configuration...
* [execute](#execute)() : This method executes the HttpKernel :
1...
* [handle](#handle)() : Makes the HttpServer handle the ServerRequestInterface and returns its Resp...

## Protected methods

* [alterResponse](#alterResponse)()
* [alterRequest](#alterRequest)()

## Static methods

### `create()`
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

#### Return type : `static`

<hr>

### `guardHttp()`
This function exit the program if PHP is run from Cli context.

<hr>

### `createFromConfiguration()`
This static function returns a new HttpKernel with specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\Server\HttpServer $server`

<hr>

### `create()`
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

#### Return type : `static`

<hr>

### `guardHttp()`
This function exit the program if PHP is run from Cli context.

<hr>

### `createFromConfiguration()`
This static function returns a new HttpKernel with specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `execute()`
This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.

<hr>

### `handle()`
Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $serverRequest`

#### Return type : `Thor\Http\Response\ResponseInterface`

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


