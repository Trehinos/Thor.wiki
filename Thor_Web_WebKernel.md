# WebKernel `class`

**Namesepace** : `Thor\Web\WebKernel`

WebKernel of Thor. It is by default instantiated with the `index.php` entry point.

Works like the HttpKernel but with a WebServer instead of HttpServer.

## Static methods

### function create()
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

#### Return type

static### function createFromConfiguration()
This static function returns a new WebKernel with specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function guardHttp()
This function exit the program if PHP is run from Cli context.

#### Return type

void
## Public methods

### function __construct()


#### Parameters

* Thor\Web\WebServer $webServer

#### Return type

### function create()
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

#### Return type

static### function createFromConfiguration()
This static function returns a new WebKernel with specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function handle()
Makes the WebServer handle the ServerRequestInterface and returns its ResponseInterface.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $serverRequest

#### Return type

Thor\Http\Response\ResponseInterface### function guardHttp()
This function exit the program if PHP is run from Cli context.

#### Return type

void### function execute()
This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.

#### Return type

void
## Protected methods

### function alterResponse()


#### Parameters

* Thor\Http\Response\ResponseInterface $response

#### Return type

Thor\Http\Response\ResponseInterface### function alterRequest()


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

#### Return type

Thor\Http\Request\ServerRequestInterface
