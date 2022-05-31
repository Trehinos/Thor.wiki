# NetworkExceptionInterface `interface`

**Namesepace** : `Thor\Http\Client\NetworkExceptionInterface`

Thrown when the request cannot be completed because of network issues.

There is no response object as this exception is thrown when no response has been received.

Example: the target host name can not be resolved or the connection failed.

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



