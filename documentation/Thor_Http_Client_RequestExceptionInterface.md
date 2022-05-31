# RequestExceptionInterface `interface`

**Namesepace** : `Thor\Http\Client\RequestExceptionInterface`

Exception for when a request failed.

Examples:
- Request is invalid (e.g. method is missing)
- Runtime request errors (e.g. the body stream is not seekable)

## Public methods

### function getRequest : Thor\Http\Request\RequestInterface
Returns the request.

The request object MAY be a different object from the one passed to ClientInterface::sendRequest()

### function getMessage : string


### function getCode : 


### function getFile : string


### function getLine : int


### function getTrace : array


### function getPrevious : ?Throwable


### function getTraceAsString : string


### function __toString : string



