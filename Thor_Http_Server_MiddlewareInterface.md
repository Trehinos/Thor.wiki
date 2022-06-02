# MiddlewareInterface `interface`

> **FQN** : `Thor\Http\Server\MiddlewareInterface`  

  Participant in processing a server request and response.  
 An HTTP middleware component participates in processing an HTTP message:  by acting on the request, generating the response, or forwarding the  request to a subsequent middleware and possibly acting on its response.

## Summary

### Public methods

* [process](#process)() :  Process an incoming server request...

## Details

### Public methods

#### `process()`
  Process an incoming server request.  
 Processes an incoming server request in order to produce a response.  If unable to produce the response itself, it may delegate to the provided  request handler to do so.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`
* [RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface) `$handler`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


