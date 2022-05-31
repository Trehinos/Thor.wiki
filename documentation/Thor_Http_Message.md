# Message `class`

**Namesepace** : `Thor\Http\Message`

Default base implementation of MessageInterface.

## Public methods

### function __construct : 


#### Parameters

* Thor\Http\ProtocolVersion $version
* array $headers
* Thor\Stream\StreamInterface $body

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


