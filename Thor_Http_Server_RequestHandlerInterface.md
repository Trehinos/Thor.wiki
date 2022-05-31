# RequestHandlerInterface `interface`

**Namesepace** : `Thor\Http\Server\RequestHandlerInterface`

Handles a server request and produces a response.    
    
An HTTP request handler process an HTTP request in order to produce an    
HTTP response.

## Public methods

* [handle](#handle)() : Handles a request and produces a response.    
    
May call other collaborating code to generate the response.


## Public methods

### handle()
Handles a request and produces a response.    
    
May call other collaborating code to generate the response.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

#### Return type

Thor\Http\Response\ResponseInterface


