# Request `class`

**Namesepace** : `Thor\Http\Request\Request`

Describes a base HTTP Request.

This class is not attended to be instantiated directly in any project.

## Static methods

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

* Thor\Http\ProtocolVersion $version
* array $headers
* Thor\Stream\StreamInterface $body
* Thor\Http\Request\HttpMethod $method
* thor\Http\UriInterface $target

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


