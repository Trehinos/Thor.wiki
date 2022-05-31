# RequestExceptionInterface `interface`

**Namesepace** : `Thor\Http\Client\RequestExceptionInterface`

Exception for when a request failed.

Examples:
- Request is invalid (e.g. method is missing)
- Runtime request errors (e.g. the body stream is not seekable)

## Public methods

### function getRequest()
Returns the request.

The request object MAY be a different object from the one passed to ClientInterface::sendRequest()

#### Return type

Thor\Http\Request\RequestInterface### function getMessage()


#### Return type

string### function getCode()


#### Return type

### function getFile()


#### Return type

string### function getLine()


#### Return type

int### function getTrace()


#### Return type

array### function getPrevious()


#### Return type

?Throwable### function getTraceAsString()


#### Return type

string### function __toString()


#### Return type

string
