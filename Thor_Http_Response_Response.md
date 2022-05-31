# Response `class`

**Namesepace** : `Thor\Http\Response\Response`

Describes a Response of an HTTP Request.

## Static methods

### function create : self
Creates a new Response with default parameters.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function createFromStatus : self
Creates a Response from its status.

The body will be filled with the reason phrase corresponding the status.

#### Parameters

* Thor\Http\Response\HttpStatus $status
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)


## Public methods

### function __construct : 


#### Parameters

* Thor\Http\ProtocolVersion $version
* array $headers
* Thor\Stream\StreamInterface $body
* Thor\Http\Response\HttpStatus $status

### function create : self
Creates a new Response with default parameters.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function createFromStatus : self
Creates a Response from its status.

The body will be filled with the reason phrase corresponding the status.

#### Parameters

* Thor\Http\Response\HttpStatus $status
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function getRaw : string
Gets the string corresponding the current request.

### function getStatusCode : int


### function withStatus : static


#### Parameters

* Thor\Http\Response\HttpStatus $status

### function getReasonPhrase : string


### function getStatus : Thor\Http\Response\HttpStatus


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


