# MiddlewareInterface `interface`

**Namespace** : `Thor\Http\Server\MiddlewareInterface`

Participant in processing a server request and res
## Public methods

* [process](#process)() : Process an incoming server request.
Processes an i

## Public methods

### `process()`
Process an incoming server request.
Processes an incoming server request in order to produce a response.
If unable to produce the response itself, it may delegate to the provided
request handler to do so.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`
* `Thor\Http\Server\RequestHandlerInterface $handler`

#### Return type : `Thor\Http\Response\ResponseInterface`


