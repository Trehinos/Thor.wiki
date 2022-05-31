# Thor\Web\WebServer  

Handles a ServerRequestInterface and send a ResponseInterface.

In comparison with an HttpServer, this server handles a Twig Environment.  

## Implements:
Thor\Http\Server\RequestHandlerInterface

## Extend:

Thor\Http\Server\HttpServer

## Methods

| Name | Description |
|------|-------------|
|[getTwig](#webservergettwig)|Gets the Twig Environment of the server.|

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\http\server\httpserver.__construct.php) | - |
|generateUrl|Generates an Uri from the routeName.|
|getHandler|Gets the handler from $name in this server's PdoCollection.|
|getLanguage|Gets the dictionary of the server.|
|getPdos|Gets the PdoCollection.|
|getRequest|Gets the served request.|
|getRequester|Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection.|
|getRouter|Gets the router of this server.|
|getSecurity|Returns the security context of the server.|
| [handle](https://secure.php.net/manual/en/thor\http\server\httpserver.handle.php) | - |
|redirect|Returns a redirect Response depending on the routeName.|
|redirectTo|Returns a redirect Response to the specified Uri.|
|setSecurity|Sets the security context of the server.|



### WebServer::getTwig  

**Description**

```php
public getTwig (void)
```

Gets the Twig Environment of the server. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Environment`




<hr />

