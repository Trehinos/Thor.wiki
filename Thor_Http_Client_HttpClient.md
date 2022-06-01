# HttpClient `abstract class`

> **Implements** : [ClientInterface](Thor_Http_Client_ClientInterface)  
> **Namespace** : `Thor\Http\Client\HttpClient`

## Public methods

* [__construct](#__construct)()
* [operation](#operation)()
* [getAuthenticationToken](#getAuthenticationToken)()
* [sendRequest](#sendRequest)()

## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\Client\CurlClient $curl`
* `string $baseUrl`

<hr>

### `operation()`
#### Parameters

* `Thor\Http\Request\HttpMethod $method`
* `string $operation`
* `array $queryParameters = []`
* `array|string|null $data = null`
* `Thor\Web\Headers $headers = (...)`
* `bool $isJson = true`
* `bool $isAuthenticated = false`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `getAuthenticationToken()`
#### Return type : `?string`

<hr>

### `sendRequest()`
#### Parameters

* `Thor\Http\Request\RequestInterface $request`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>


