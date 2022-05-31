# WebKernel `class`

**Namesepace** : `Thor\Web\WebKernel`

WebKernel of Thor. It is by default instantiated with the `index.php` entry point.

Works like the HttpKernel but with a WebServer instead of HttpServer.

## Static methods

### function create : static
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

### function createFromConfiguration : static
This static function returns a new WebKernel with specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

### function guardHttp : void
This function exit the program if PHP is run from Cli context.


## Public methods

### function __construct : 


#### Parameters

* Thor\Web\WebServer $webServer

### function create : static
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

### function createFromConfiguration : static
This static function returns a new WebKernel with specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

### function handle : Thor\Http\Response\ResponseInterface
Makes the WebServer handle the ServerRequestInterface and returns its ResponseInterface.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $serverRequest

### function guardHttp : void
This function exit the program if PHP is run from Cli context.

### function execute : void
This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.


## Protected methods

### function alterResponse : Thor\Http\Response\ResponseInterface


#### Parameters

* Thor\Http\Response\ResponseInterface $response

### function alterRequest : Thor\Http\Request\ServerRequestInterface


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request


