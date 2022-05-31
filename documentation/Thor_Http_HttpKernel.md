# HttpKernel `class`

**Namesepace** : `Thor\Http\HttpKernel`

HttpKernel of Thor. It is by default instantiated with the `api.php` entry point.

## Static methods

### function create : static
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

### function guardHttp : void
This function exit the program if PHP is run from Cli context.

### function createFromConfiguration : static
This static function returns a new HttpKernel with specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config


## Public methods

### function __construct : 


#### Parameters

* Thor\Http\Server\HttpServer $server

### function create : static
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

### function guardHttp : void
This function exit the program if PHP is run from Cli context.

### function createFromConfiguration : static
This static function returns a new HttpKernel with specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

### function execute : void
This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.

### function handle : Thor\Http\Response\ResponseInterface
Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $serverRequest


## Protected methods

### function alterResponse : Thor\Http\Response\ResponseInterface


#### Parameters

* Thor\Http\Response\ResponseInterface $response

### function alterRequest : Thor\Http\Request\ServerRequestInterface


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request


