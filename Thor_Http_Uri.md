# Uri `class`

**Namesepace** : `Thor\Http\Uri`

Holds and manages an URI.

## Static methods

### function fromGlobals()
Creates and returns an URI from $_SERVER globals.

#### Return type

Thor\Http\UriInterface### function extractHostAndPortFromAuthority()


#### Parameters

* string $authority

#### Return type

array### function create()
Creates an URI from the specified string.

#### Parameters

* string $url

#### Return type

self|false
## Public methods

### function fromGlobals()
Creates and returns an URI from $_SERVER globals.

#### Return type

Thor\Http\UriInterface### function create()
Creates an URI from the specified string.

#### Parameters

* string $url

#### Return type

self|false### function withScheme()


#### Parameters

* string $scheme

#### Return type

static### function withHost()


#### Parameters

* string $host

#### Return type

static### function withPort()


#### Parameters

* ?int $port = null

#### Return type

static### function withPath()


#### Parameters

* string $path

#### Return type

static### function withQuery()


#### Parameters

* array $queryArguments

#### Return type

static### function withUserInfo()


#### Parameters

* string $user
* ?string $password = null

#### Return type

static### function withFragment()


#### Parameters

* string $fragment

#### Return type

static### function __toString()


#### Return type

string### function getQuery()


#### Return type

string### function getFragment()


#### Return type

string### function getPath()


#### Return type

string### function getAuthority()


#### Return type

string### function getScheme()


#### Return type

string### function getPort()


#### Return type

?int### function getUserInfo()


#### Return type

string### function getHost()


#### Return type

string
