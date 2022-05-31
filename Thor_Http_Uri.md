# Uri `class`

**Namesepace** : `Thor\Http\Uri`

Holds and manages an URI.

## Static methods

### function fromGlobals : Thor\Http\UriInterface
Creates and returns an URI from $_SERVER globals.

### function extractHostAndPortFromAuthority : array


#### Parameters

* string $authority

### function create : self|false
Creates an URI from the specified string.

#### Parameters

* string $url


## Public methods

### function fromGlobals : Thor\Http\UriInterface
Creates and returns an URI from $_SERVER globals.

### function create : self|false
Creates an URI from the specified string.

#### Parameters

* string $url

### function withScheme : static


#### Parameters

* string $scheme

### function withHost : static


#### Parameters

* string $host

### function withPort : static


#### Parameters

* ?int $port = null

### function withPath : static


#### Parameters

* string $path

### function withQuery : static


#### Parameters

* array $queryArguments

### function withUserInfo : static


#### Parameters

* string $user
* ?string $password = null

### function withFragment : static


#### Parameters

* string $fragment

### function __toString : string


### function getQuery : string


### function getFragment : string


### function getPath : string


### function getAuthority : string


### function getScheme : string


### function getPort : ?int


### function getUserInfo : string


### function getHost : string



