# CurlClient `final class`

**Namesepace** : `Thor\Http\Client\CurlClient`

Provides an implementation of ClientInterface to send requests with Curl.

## Static methods

### function toHeadersLines()
Transforms a ['Header' => value] array to an array :
* ['Header: value'] if value is a string,
* ['Header: value1, value2...'] if value is an array.

#### Parameters

* array $headers

#### Return type

array
## Public methods

### function __construct()


#### Return type

### function sendRequest()
Sends the specified request and returns the server's response.

#### Parameters

* Thor\Http\Request\RequestInterface $request

#### Return type

Thor\Http\Response\ResponseInterface### function execute()
Sends the request to the server.

#### Return type

?Thor\Http\Response\ResponseInterface### function prepare()
Prepares a request to be sent with `execute()`.

#### Parameters

* Thor\Http\Request\RequestInterface $request

#### Return type

self### function toHeadersLines()
Transforms a ['Header' => value] array to an array :
* ['Header: value'] if value is a string,
* ['Header: value1, value2...'] if value is an array.

#### Parameters

* array $headers

#### Return type

array### function getCurlHandle()
Returns the CurlHandle of this client.

#### Return type

CurlHandle### function __destruct()


#### Return type


