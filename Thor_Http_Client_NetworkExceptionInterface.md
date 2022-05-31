# NetworkExceptionInterface `interface`

**Namespace** : `Thor\Http\Client\NetworkExceptionInterface`

Thrown when the request cannot be completed because of network issues.  
  There is no response object as this exception is thrown when no response has been received.  
  Example: the target host name can not be resolved or the connection failed.

## Public methods

* [getRequest](#getRequest)() : Returns the request.  
  The request object MAY be a different object from the one passed to ClientInterface::sendRequest()
* [getMessage](#getMessage)()1
* [getCode](#getCode)()1
* [getFile](#getFile)()1
* [getLine](#getLine)()1
* [getTrace](#getTrace)()1
* [getPrevious](#getPrevious)()1
* [getTraceAsString](#getTraceAsString)()1
* [__toString](#__toString)()1

## Public methods

### `getRequest()`
Returns the request.  
  The request object MAY be a different object from the one passed to ClientInterface::sendRequest()

#### Return type : `Thor\Http\Request\RequestInterface`

### `getMessage()`
#### Return type : `string`

### `getCode()`
#### Return type : ``

### `getFile()`
#### Return type : `string`

### `getLine()`
#### Return type : `int`

### `getTrace()`
#### Return type : `array`

### `getPrevious()`
#### Return type : `?Throwable`

### `getTraceAsString()`
#### Return type : `string`

### `__toString()`
#### Return type : `string`


