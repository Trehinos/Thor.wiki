# HttpKernel `class`

**Namesepace** : `Thor\Http\HttpKernel`

HttpKernel of Thor. It is by default instantiated with the `api.php` entry point.

## Static methods

### function create()
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

#### Return type

static### function guardHttp()
This function exit the program if PHP is run from Cli context.

#### Return type

void### function createFromConfiguration()
This static function returns a new HttpKernel with specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static
## Public methods

### function __construct()


#### Parameters

* Thor\Http\Server\HttpServer $server

#### Return type

### function create()
This function return a new kernel.

It loads the configuration files and use it to instantiate the Kernel.

#### Return type

static### function guardHttp()
This function exit the program if PHP is run from Cli context.

#### Return type

void### function createFromConfiguration()
This static function returns a new HttpKernel with specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function execute()
This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.

#### Return type

void### function handle()
Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $serverRequest

#### Return type

Thor\Http\Response\ResponseInterface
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
