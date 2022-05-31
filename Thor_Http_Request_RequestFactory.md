# RequestFactory `final class`

**Namesepace** : `Thor\Http\Request\RequestFactory`



## Static methods

### function get()


#### Parameters

* Thor\Http\UriInterface $uri
* array $headers = []

#### Return type

Thor\Http\Request\Request### function http11Request()
Performs a Request::create() with some default headers


Host: $uri->getHost()
Content-length: strlen($data)

#### Parameters

* Thor\Http\Request\HttpMethod $method
* Thor\Http\UriInterface $uri
* string $data = ""
* array $headers = []
* string $contentType = "text/plain"

#### Return type

Thor\Http\Request\Request### function head()


#### Parameters

* Thor\Http\UriInterface $uri
* array $headers = []

#### Return type

Thor\Http\Request\Request### function post()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

#### Return type

Thor\Http\Request\Request### function formPost()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []
* ?string $boundary = null

#### Return type

Thor\Http\Request\Request### function multipart()


#### Parameters

* array $data
* string $boundary
* string $contentDisposition = "form-data"

#### Return type

string### function jsonPost()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

#### Return type

Thor\Http\Request\Request### function put()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

#### Return type

Thor\Http\Request\Request### function jsonPut()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

#### Return type

Thor\Http\Request\Request
## Public methods

### function get()


#### Parameters

* Thor\Http\UriInterface $uri
* array $headers = []

#### Return type

Thor\Http\Request\Request### function http11Request()
Performs a Request::create() with some default headers


Host: $uri->getHost()
Content-length: strlen($data)

#### Parameters

* Thor\Http\Request\HttpMethod $method
* Thor\Http\UriInterface $uri
* string $data = ""
* array $headers = []
* string $contentType = "text/plain"

#### Return type

Thor\Http\Request\Request### function head()


#### Parameters

* Thor\Http\UriInterface $uri
* array $headers = []

#### Return type

Thor\Http\Request\Request### function post()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

#### Return type

Thor\Http\Request\Request### function formPost()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []
* ?string $boundary = null

#### Return type

Thor\Http\Request\Request### function multipart()


#### Parameters

* array $data
* string $boundary
* string $contentDisposition = "form-data"

#### Return type

string### function jsonPost()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

#### Return type

Thor\Http\Request\Request### function put()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

#### Return type

Thor\Http\Request\Request### function jsonPut()


#### Parameters

* Thor\Http\UriInterface $uri
* array $data
* array $headers = []

#### Return type

Thor\Http\Request\Request
## Public properties

### userAgent:string

