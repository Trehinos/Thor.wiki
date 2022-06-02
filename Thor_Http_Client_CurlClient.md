# CurlClient `final class`

> **FQN** : `Thor\Http\Client\CurlClient`  
> **Implements** : [ClientInterface](Thor_Http_Client_ClientInterface)  

  Provides an implementation of ClientInterface to send requests with Curl.

## Summary

### Static methods

* [toHeadersLines](#toHeadersLines)() :  Transforms a ['Header' => value] array to an array :   * ['Header: value']...

### Public methods

* [__construct](#__construct)()
* [sendRequest](#sendRequest)() :  Sends the specified request and returns the server's response...
* [execute](#execute)() :  Sends the request to the server...
* [prepare](#prepare)() :  Prepares a request to be sent with `execute()`...
* [getCurlHandle](#getCurlHandle)() :  Returns the CurlHandle of this client...
* [__destruct](#__destruct)()

## Details

### Static methods

#### `toHeadersLines()`
  Transforms a ['Header' => value] array to an array :   * ['Header: value'] if value is a string,   * ['Header: value1, value2...'] if value is an array.

##### Parameters

* `array` `$headers`

##### Return type : `array`

<hr>


### Public methods

#### `__construct()`
<hr>

#### `sendRequest()`
  Sends the specified request and returns the server's response.

##### Parameters

* [RequestInterface](Thor_Http_Request_RequestInterface) `$request`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `execute()`
  Sends the request to the server.

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `prepare()`
  Prepares a request to be sent with `execute()`.

##### Parameters

* [RequestInterface](Thor_Http_Request_RequestInterface) `$request`

##### Return type : `self`

<hr>

#### `getCurlHandle()`
  Returns the CurlHandle of this client.

##### Return type : `CurlHandle`

<hr>

#### `__destruct()`
<hr>


