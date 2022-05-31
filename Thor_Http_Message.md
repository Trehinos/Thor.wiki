# Message `class`

**Namesepace** : `Thor\Http\Message`

Default base implementation of MessageInterface.

## Public methods

### function __construct()


#### Parameters

* Thor\Http\ProtocolVersion $version
* array $headers
* Thor\Stream\StreamInterface $body

#### Return type

### function getProtocolVersion()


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
