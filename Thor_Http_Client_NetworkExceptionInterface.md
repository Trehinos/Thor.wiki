# NetworkExceptionInterface `interface`

**Namespace** : `Thor\Http\Client\NetworkExceptionInterface`

Thrown when the request cannot be completed because of network issues...
## Public methods

* [getRequest](#getRequest)() : Returns the request...
* [getMessage](#getMessage)()
* [getCode](#getCode)()
* [getFile](#getFile)()
* [getLine](#getLine)()
* [getTrace](#getTrace)()
* [getPrevious](#getPrevious)()
* [getTraceAsString](#getTraceAsString)()
* [__toString](#__toString)()

## Public methods

### `getRequest()`
Returns the request.

The request object MAY be a different object from the one passed to ClientInterface::sendRequest()

#### Return type : `Thor\Http\Request\RequestInterface`

<hr>

### `getMessage()`
#### Return type : `string`

<hr>

### `getCode()`
<hr>

### `getFile()`
#### Return type : `string`

<hr>

### `getLine()`
#### Return type : `int`

<hr>

### `getTrace()`
#### Return type : `array`

<hr>

### `getPrevious()`
#### Return type : `?Throwable`

<hr>

### `getTraceAsString()`
#### Return type : `string`

<hr>

### `__toString()`
#### Return type : `string`

<hr>


