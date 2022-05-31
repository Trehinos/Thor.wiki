# ServerRequest `class`

**Namesepace** : `Thor\Http\Request\ServerRequest`

Describes an HTTP Request send to a Server.

## Static methods

### function create()
Creates a new Request with some parameters as optionals.

#### Parameters

* Thor\Http\Request\HttpMethod $method
* thor\Http\UriInterface $target
* string $data = ""
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

self
## Public methods

### function __construct()


#### Parameters

* Thor\Http\ProtocolVersion $version
* array $headers
* Thor\Stream\StreamInterface $body
* Thor\Http\Request\HttpMethod $method
* thor\Http\UriInterface $target
* array $attributes = []
* array $cookies = []
* object|array|null $parsedBody = null
* array $queryParams = []
* array $serverParams = []
* array $uploadedFiles = []

#### Return type

### function getServerParams()


#### Return type

array### function getCookieParams()


#### Return type

array### function withCookieParams()


#### Parameters

* array $cookies

#### Return type

static### function getQueryParams()


#### Return type

array### function withQueryParams()


#### Parameters

* array $query

#### Return type

static### function getUploadedFiles()


#### Return type

array### function withUploadedFiles()


#### Parameters

* array $uploadedFiles

#### Return type

static### function getParsedBody()


#### Return type

object|array|null### function withParsedBody()


#### Parameters

* object|array|null $data

#### Return type

static### function getAttributes()


#### Return type

array### function getAttribute()


#### Parameters

* string $name
* mixed $default = null

#### Return type

mixed### function withAttribute()


#### Parameters

* string $name
* mixed $value

#### Return type

static### function withoutAttribute()


#### Parameters

* string $name

#### Return type

static### function create()
Creates a new Request with some parameters as optionals.

#### Parameters

* Thor\Http\Request\HttpMethod $method
* thor\Http\UriInterface $target
* string $data = ""
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

self### function getRaw()
Gets the string corresponding the current request.

#### Return type

string### function getRequestTarget()


#### Return type

string### function withRequestTarget()


#### Parameters

* string $requestTarget

#### Return type

static### function getMethod()


#### Return type

Thor\Http\Request\HttpMethod### function withMethod()


#### Parameters

* Thor\Http\Request\HttpMethod $method

#### Return type

static### function getUri()


#### Return type

thor\Http\UriInterface### function withUri()


#### Parameters

* thor\Http\UriInterface $uri
* bool $preserveHost = false

#### Return type

static### function getProtocolVersion()


#### Return type

Thor\Http\ProtocolVersion### function withProtocolVersion()


#### Parameters

* Thor\Http\ProtocolVersion $version

#### Return type

static### function getHeaders()


#### Return type

array### function getHeaderLine()


#### Parameters

* string $name

#### Return type

string### function getHeader()


#### Parameters

* string $name

#### Return type

array### function hasHeader()


#### Parameters

* string $name

#### Return type

bool### function withHeader()


#### Parameters

* string $name
* array|string $value

#### Return type

static### function withAddedHeader()


#### Parameters

* string $name
* array|string $value

#### Return type

static### function withoutHeader()


#### Parameters

* string $name

#### Return type

static### function getBody()


#### Return type

Thor\Stream\StreamInterface### function withBody()


#### Parameters

* Thor\Stream\StreamInterface $body

#### Return type

static
