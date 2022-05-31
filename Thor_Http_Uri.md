# Uri `class`

**Namespace** : `Thor\Http\Uri`

Holds and manages an URI.

## Static methods

* [fromGlobals](#fromGlobals)() : Creates and returns an URI from $_SERVER globals.
* [extractHostAndPortFromAuthority](#extractHostAndPortFromAuthority)()1
* [create](#create)() : Creates an URI from the specified string.

## Public methods

* [fromGlobals](#fromGlobals)() : Creates and returns an URI from $_SERVER globals.
* [create](#create)() : Creates an URI from the specified string.
* [withScheme](#withScheme)()1
* [withHost](#withHost)()1
* [withPort](#withPort)()1
* [withPath](#withPath)()1
* [withQuery](#withQuery)()1
* [withUserInfo](#withUserInfo)()1
* [withFragment](#withFragment)()1
* [__toString](#__toString)()1
* [getQuery](#getQuery)()1
* [getFragment](#getFragment)()1
* [getPath](#getPath)()1
* [getAuthority](#getAuthority)()1
* [getScheme](#getScheme)()1
* [getPort](#getPort)()1
* [getUserInfo](#getUserInfo)()1
* [getHost](#getHost)()1

## Static methods

### `fromGlobals()`
Creates and returns an URI from $_SERVER globals.

#### Return type : `Thor\Http\UriInterface`

### `extractHostAndPortFromAuthority()`
#### Parameters

* `string $authority`

#### Return type : `array`

### `create()`
Creates an URI from the specified string.

#### Parameters

* `string $url`

#### Return type : `self|false`


## Public methods

### `fromGlobals()`
Creates and returns an URI from $_SERVER globals.

#### Return type : `Thor\Http\UriInterface`

### `create()`
Creates an URI from the specified string.

#### Parameters

* `string $url`

#### Return type : `self|false`

### `withScheme()`
#### Parameters

* `string $scheme`

#### Return type : `static`

### `withHost()`
#### Parameters

* `string $host`

#### Return type : `static`

### `withPort()`
#### Parameters

* `?int $port = null`

#### Return type : `static`

### `withPath()`
#### Parameters

* `string $path`

#### Return type : `static`

### `withQuery()`
#### Parameters

* `array $queryArguments`

#### Return type : `static`

### `withUserInfo()`
#### Parameters

* `string $user`
* `?string $password = null`

#### Return type : `static`

### `withFragment()`
#### Parameters

* `string $fragment`

#### Return type : `static`

### `__toString()`
#### Return type : `string`

### `getQuery()`
#### Return type : `string`

### `getFragment()`
#### Return type : `string`

### `getPath()`
#### Return type : `string`

### `getAuthority()`
#### Return type : `string`

### `getScheme()`
#### Return type : `string`

### `getPort()`
#### Return type : `?int`

### `getUserInfo()`
#### Return type : `string`

### `getHost()`
#### Return type : `string`


