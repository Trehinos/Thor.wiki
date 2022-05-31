# CurlClient `final class`

**Namesepace** : `Thor\Http\Client\CurlClient`

Provides an implementation of ClientInterface to send requests with Curl.

## Static methods

### function toHeadersLines : array
Transforms a ['Header' => value] array to an array :
* ['Header: value'] if value is a string,
* ['Header: value1, value2...'] if value is an array.

#### Parameters

* array $headers


## Public methods

### function __construct : 


### function sendRequest : Thor\Http\Response\ResponseInterface
Sends the specified request and returns the server's response.

#### Parameters

* Thor\Http\Request\RequestInterface $request

### function execute : ?Thor\Http\Response\ResponseInterface
Sends the request to the server.

### function prepare : self
Prepares a request to be sent with `execute()`.

#### Parameters

* Thor\Http\Request\RequestInterface $request

### function toHeadersLines : array
Transforms a ['Header' => value] array to an array :
* ['Header: value'] if value is a string,
* ['Header: value1, value2...'] if value is an array.

#### Parameters

* array $headers

### function getCurlHandle : CurlHandle
Returns the CurlHandle of this client.

### function __destruct : 



