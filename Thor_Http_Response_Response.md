# Response `class`

**Namesepace** : `Thor\Http\Response\Response`

Describes a Response of an HTTP Request.

## Static methods

### function create()
Creates a new Response with default parameters.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

self### function createFromStatus()
Creates a Response from its status.

The body will be filled with the reason phrase corresponding the status.

#### Parameters

* Thor\Http\Response\HttpStatus $status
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
* Thor\Http\Response\HttpStatus $status

#### Return type

### function create()
Creates a new Response with default parameters.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

self### function createFromStatus()
Creates a Response from its status.

The body will be filled with the reason phrase corresponding the status.

#### Parameters

* Thor\Http\Response\HttpStatus $status
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

self### function getRaw()
Gets the string corresponding the current request.

#### Return type

string### function getStatusCode()


#### Return type

int### function withStatus()


#### Parameters

* Thor\Http\Response\HttpStatus $status

#### Return type

static### function getReasonPhrase()


#### Return type

string### function getStatus()


#### Return type

Thor\Http\Response\HttpStatus### function getProtocolVersion()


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
