# RequestExceptionInterface `interface`

> **Implements** : [ClientExceptionInterface](Thor_Http_Client_ClientExceptionInterface), [Stringable](Stringable), [Throwable](Throwable)  
> **Namespace** : `Thor\Http\Client\RequestExceptionInterface`

Exception for when a request failed.

Examples:
- Request is invalid (e.g. method is missing)
- Runtime request errors (e.g. the body stream is not seekable)

## Public methods

* [getRequest](#getRequest)() : Returns the request...

## Public methods

### `getRequest()`
Returns the request.

The request object MAY be a different object from the one passed to ClientInterface::sendRequest()

#### Return type : `[RequestInterface](Thor_Http_Request_RequestInterface)`

<hr>


