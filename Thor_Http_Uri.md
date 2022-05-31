# Uri `class`

**Namespace** : `Thor\Http\Uri`

Holds and manages an URI...
## Static methods

* [fromGlobals](#fromGlobals)() : Creates and returns an URI from $_SERVER globals...
* [extractHostAndPortFromAuthority](#extractHostAndPortFromAuthority)()
* [create](#create)() : Creates an URI from the specified string...

## Public methods

* [fromGlobals](#fromGlobals)() : Creates and returns an URI from $_SERVER globals...
* [create](#create)() : Creates an URI from the specified string...
* [withScheme](#withScheme)()
* [withHost](#withHost)()
* [withPort](#withPort)()
* [withPath](#withPath)()
* [withQuery](#withQuery)()
* [withUserInfo](#withUserInfo)()
* [withFragment](#withFragment)()
* [__toString](#__toString)()
* [getQuery](#getQuery)()
* [getFragment](#getFragment)()
* [getPath](#getPath)()
* [getAuthority](#getAuthority)()
* [getScheme](#getScheme)()
* [getPort](#getPort)()
* [getUserInfo](#getUserInfo)()
* [getHost](#getHost)()

## Static methods

### `fromGlobals()`
Creates and returns an URI from $_SERVER globals.

#### Return type : `Thor\Http\UriInterface`

<hr>

### `extractHostAndPortFromAuthority()`
#### Parameters

* `string $authority`

#### Return type : `array`

<hr>

### `create()`
Creates an URI from the specified string.

#### Parameters

* `string $url`

#### Return type : `self|false`

<hr>


## Public methods

### `fromGlobals()`
Creates and returns an URI from $_SERVER globals.

#### Return type : `Thor\Http\UriInterface`

<hr>

### `create()`
Creates an URI from the specified string.

#### Parameters

* `string $url`

#### Return type : `self|false`

<hr>

### `withScheme()`
#### Parameters

* `string $scheme`

#### Return type : `static`

<hr>

### `withHost()`
#### Parameters

* `string $host`

#### Return type : `static`

<hr>

### `withPort()`
#### Parameters

* `?int $port = null`

#### Return type : `static`

<hr>

### `withPath()`
#### Parameters

* `string $path`

#### Return type : `static`

<hr>

### `withQuery()`
#### Parameters

* `array $queryArguments`

#### Return type : `static`

<hr>

### `withUserInfo()`
#### Parameters

* `string $user`
* `?string $password = null`

#### Return type : `static`

<hr>

### `withFragment()`
#### Parameters

* `string $fragment`

#### Return type : `static`

<hr>

### `__toString()`
#### Return type : `string`

<hr>

### `getQuery()`
#### Return type : `string`

<hr>

### `getFragment()`
#### Return type : `string`

<hr>

### `getPath()`
#### Return type : `string`

<hr>

### `getAuthority()`
#### Return type : `string`

<hr>

### `getScheme()`
#### Return type : `string`

<hr>

### `getPort()`
#### Return type : `?int`

<hr>

### `getUserInfo()`
#### Return type : `string`

<hr>

### `getHost()`
#### Return type : `string`

<hr>


