# JsonRequest `class`

**Namesepace** : `Thor\Http\Request\JsonRequest`

A class too create Json APIs.

## Static methods

### function encode : string
Encodes specified data to JSON.

#### Parameters

* mixed $data

### function decode : array|string|int|float|bool|null
Decodes the specified JSON string to a scalar or an array.

#### Parameters

* string $json

### function create : self
Creates a new Request with some parameters as optionals.

#### Parameters

* Thor\Http\Request\HttpMethod $method
* thor\Http\UriInterface $target
* string $data = ""
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)


## Public methods

### function __construct : 


#### Parameters

* Thor\Http\Request\HttpMethod $method
* string $target
* mixed $data = null
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function encode : string
Encodes specified data to JSON.

#### Parameters

* mixed $data

### function getData : array|string|int|float|bool|null
Get data as a decoded JSON (it can be any scalar or array).

### function decode : array|string|int|float|bool|null
Decodes the specified JSON string to a scalar or an array.

#### Parameters

* string $json

### function create : self
Creates a new Request with some parameters as optionals.

#### Parameters

* Thor\Http\Request\HttpMethod $method
* thor\Http\UriInterface $target
* string $data = ""
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function getRaw : string
Gets the string corresponding the current request.

### function getRequestTarget : string


### function withRequestTarget : static


#### Parameters

* string $requestTarget

### function getMethod : Thor\Http\Request\HttpMethod


### function withMethod : static


#### Parameters

* Thor\Http\Request\HttpMethod $method

### function getUri : thor\Http\UriInterface


### function withUri : static


#### Parameters

* thor\Http\UriInterface $uri
* bool $preserveHost = false

### function getProtocolVersion : Thor\Http\ProtocolVersion


### function withProtocolVersion : static


#### Parameters

* Thor\Http\ProtocolVersion $version

### function getHeaders : array


### function getHeaderLine : string


#### Parameters

* string $name

### function getHeader : array


#### Parameters

* string $name

### function hasHeader : bool


#### Parameters

* string $name

### function withHeader : static


#### Parameters

* string $name
* array|string $value

### function withAddedHeader : static


#### Parameters

* string $name
* array|string $value

### function withoutHeader : static


#### Parameters

* string $name

### function getBody : Thor\Stream\StreamInterface


### function withBody : static


#### Parameters

* Thor\Stream\StreamInterface $body


