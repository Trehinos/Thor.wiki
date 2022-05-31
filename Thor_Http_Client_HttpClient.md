# HttpClient `abstract class`

**Namesepace** : `Thor\Http\Client\HttpClient`



## Public methods

### function __construct()


#### Parameters

* Thor\Http\Client\CurlClient $curl
* string $baseUrl

#### Return type

### function operation()


#### Parameters

* Thor\Http\Request\HttpMethod $method
* string $operation
* array $queryParameters = []
* array|string|null $data = null
* Thor\Web\Headers $headers = (not string)
* bool $isJson = true
* bool $isAuthenticated = false

#### Return type

Thor\Http\Response\ResponseInterface### function getAuthenticationToken()


#### Return type

?string### function sendRequest()


#### Parameters

* Thor\Http\Request\RequestInterface $request

#### Return type

Thor\Http\Response\ResponseInterface
