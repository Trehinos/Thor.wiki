# NetworkExceptionInterface `interface`

**Namesepace** : `Thor\Http\Client\NetworkExceptionInterface`

Thrown when the request cannot be completed because of network issues.

There is no response object as this exception is thrown when no response has been received.

Example: the target host name can not be resolved or the connection failed.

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
