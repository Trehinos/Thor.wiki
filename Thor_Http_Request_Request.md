# Request `class`

**Namesepace** : `Thor\Http\Request\Request`

Describes a base HTTP Request.

This class is not attended to be instantiated directly in any project.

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

#### Return type

### function create()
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
