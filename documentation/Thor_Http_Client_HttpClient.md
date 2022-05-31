# HttpClient `abstract class`

**Namesepace** : `Thor\Http\Client\HttpClient`



## Public methods

### function __construct : 


#### Parameters

* Thor\Http\Client\CurlClient $curl
* string $baseUrl

### function operation : Thor\Http\Response\ResponseInterface


#### Parameters

* Thor\Http\Request\HttpMethod $method
* string $operation
* array $queryParameters = []
* array|string|null $data = null
* Thor\Web\Headers $headers = (not string)
* bool $isJson = true
* bool $isAuthenticated = false

### function getAuthenticationToken : ?string


### function sendRequest : Thor\Http\Response\ResponseInterface


#### Parameters

* Thor\Http\Request\RequestInterface $request


