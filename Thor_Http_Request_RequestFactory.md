# RequestFactory `final class`

**Namesepace** : `Thor\Http\Request\RequestFactory`



## Static methods

### function get : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $headers = []

### function http11Request : Thor\Http\Request\Request
Performs a Request::create() with some default headers


Host: $uri->getHost()
Content-length: strlen($data)

#### Parameters

* Thor\Http\Request\HttpMethod $method
* Thor\Http\UriInterface $uri
* string $data = ""
* array $headers = []
* string $contentType = "text/plain"

### function head : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $headers = []

### function post : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

### function formPost : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []
* ?string $boundary = null

### function multipart : string


#### Parameters

* array $data
* string $boundary
* string $contentDisposition = "form-data"

### function jsonPost : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

### function put : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

### function jsonPut : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []


## Public methods

### function get : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $headers = []

### function http11Request : Thor\Http\Request\Request
Performs a Request::create() with some default headers


Host: $uri->getHost()
Content-length: strlen($data)

#### Parameters

* Thor\Http\Request\HttpMethod $method
* Thor\Http\UriInterface $uri
* string $data = ""
* array $headers = []
* string $contentType = "text/plain"

### function head : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $headers = []

### function post : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

### function formPost : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []
* ?string $boundary = null

### function multipart : string


#### Parameters

* array $data
* string $boundary
* string $contentDisposition = "form-data"

### function jsonPost : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

### function put : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

### function jsonPut : Thor\Http\Request\Request


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []


## Public properties

### userAgent:string

