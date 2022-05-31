# CurlClient `final class`

**Namespace** : `Thor\Http\Client\CurlClient`

Provides an implementation of ClientInterface to send requests with Curl...
## Static methods

* [toHeadersLines](#toHeadersLines)() : Transforms a ['Header' => value] array to an array :
* ['Header: value'] if...

## Public methods

* [__construct](#__construct)()
* [sendRequest](#sendRequest)() : Sends the specified request and returns the server's response...
* [execute](#execute)() : Sends the request to the server...
* [prepare](#prepare)() : Prepares a request to be sent with `execute()`...
* [toHeadersLines](#toHeadersLines)() : Transforms a ['Header' => value] array to an array :
* ['Header: value'] if...
* [getCurlHandle](#getCurlHandle)() : Returns the CurlHandle of this client...
* [__destruct](#__destruct)()

## Static methods

### `toHeadersLines()`
Transforms a ['Header' => value] array to an array :
* ['Header: value'] if value is a string,
* ['Header: value1, value2...'] if value is an array.

#### Parameters

* `array $headers`

#### Return type : `array`

<hr>


## Public methods

### `__construct()`
<hr>

### `sendRequest()`
Sends the specified request and returns the server's response.

#### Parameters

* `Thor\Http\Request\RequestInterface $request`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `execute()`
Sends the request to the server.

#### Return type : `?Thor\Http\Response\ResponseInterface`

<hr>

### `prepare()`
Prepares a request to be sent with `execute()`.

#### Parameters

* `Thor\Http\Request\RequestInterface $request`

#### Return type : `self`

<hr>

### `toHeadersLines()`
Transforms a ['Header' => value] array to an array :
* ['Header: value'] if value is a string,
* ['Header: value1, value2...'] if value is an array.

#### Parameters

* `array $headers`

#### Return type : `array`

<hr>

### `getCurlHandle()`
Returns the CurlHandle of this client.

#### Return type : `CurlHandle`

<hr>

### `__destruct()`
<hr>


