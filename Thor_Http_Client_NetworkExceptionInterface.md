# NetworkExceptionInterface `interface`

> **Implements** : [ClientExceptionInterface](Thor_Http_Client_ClientExceptionInterface), [Stringable](Stringable), [Throwable](Throwable)  
> **Namespace** : `Thor\Http\Client\NetworkExceptionInterface`

Thrown when the request cannot be completed because of network issues.

There is no response object as this exception is thrown when no response has been received.

Example: the target host name can not be resolved or the connection failed.

## Public methods

* [getRequest](#getRequest)() : Returns the request...

## Public methods

### `getRequest()`
Returns the request.

The request object MAY be a different object from the one passed to ClientInterface::sendRequest()

#### Return type : `[RequestInterface](Thor_Http_Request_RequestInterface)`

<hr>


