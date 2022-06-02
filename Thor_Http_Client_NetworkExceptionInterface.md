# NetworkExceptionInterface `interface`

> **FQN** : `Thor\Http\Client\NetworkExceptionInterface`  
> **Implements** : [ClientExceptionInterface](Thor_Http_Client_ClientExceptionInterface), `Stringable`, `Throwable`  

  Thrown when the request cannot be completed because of network issues.  
 There is no response object as this exception is thrown when no response has been received.  
 Example: the target host name can not be resolved or the connection failed.

## Summary

### Public methods

* [getRequest](#getRequest)() :  Returns the request...

## Details

### Public methods

#### `getRequest()`
  Returns the request.  
 The request object MAY be a different object from the one passed to ClientInterface::sendRequest()

##### Return type : [RequestInterface](Thor_Http_Request_RequestInterface)

<hr>


