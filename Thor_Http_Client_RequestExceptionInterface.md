# RequestExceptionInterface `interface`

**Namesepace** : `Thor\Http\Client\RequestExceptionInterface`

Exception for when a request failed.  
  Examples:
- Request is invalid (e.g. method is missing)
- Runtime request errors (e.g. the body stream is not seekable)

## Public methods

* [getRequest](#getRequest)() : Returns the request.  
  The request object MAY be a different object from the one passed to ClientInterface::sendRequest()

* [getMessage](#getMessage)() : 

* [getCode](#getCode)() : 

* [getFile](#getFile)() : 

* [getLine](#getLine)() : 

* [getTrace](#getTrace)() : 

* [getPrevious](#getPrevious)() : 

* [getTraceAsString](#getTraceAsString)() : 

* [__toString](#__toString)() : 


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


