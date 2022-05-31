# Thor\Web\WebKernel  

WebKernel of Thor. It is by default instantiated with the `index.php` entry point.

Works like the HttpKernel but with a WebServer instead of HttpServer.  

## Implements:
Thor\Executable, Thor\KernelInterface

## Extend:

Thor\Http\HttpKernel

## Methods

| Name | Description |
|------|-------------|

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\http\httpkernel.__construct.php) | - |
|create|This function return a new kernel.|
|createFromConfiguration|This static function returns a new HttpKernel with specified configuration.|
|execute|This method executes the HttpKernel :
1. Load a ServerRequestInterface from the globals,
2. Let the HttpServer handle it (security, controller, etc),
3. Uses the returned ResponseInterface to send the response.|
|guardHttp|This function exit the program if PHP is run from Cli context.|
|handle|Makes the HttpServer handle the ServerRequestInterface and returns its ResponseInterface.|


