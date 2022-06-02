# RequestHandlerInterface `interface`

> **FQN** : `Thor\Http\Server\RequestHandlerInterface`  

  Handles a server request and produces a response.  
 An HTTP request handler process an HTTP request in order to produce an  HTTP response.

## Summary

### Public methods

* [handle](#handle)() :  Handles a request and produces a response...

## Details

### Public methods

#### `handle()`
  Handles a request and produces a response.  
 May call other collaborating code to generate the response.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


