# HttpClient `abstract class`

**Namespace** : `Thor\Http\Client\HttpClient`

## Public methods

* [__construct](#__construct)()1
* [operation](#operation)()1
* [getAuthenticationToken](#getAuthenticationToken)()1
* [sendRequest](#sendRequest)()1

## Public methods

### `__construct()`
#### Parameters

* `Thor\Http\Client\CurlClient $curl`
* `string $baseUrl`

#### Return type : ``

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

### `getAuthenticationToken()`
#### Return type : `?string`

### `sendRequest()`
#### Parameters

* `Thor\Http\Request\RequestInterface $request`

#### Return type : `Thor\Http\Response\ResponseInterface`


