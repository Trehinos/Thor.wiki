# Uri `class`

> **Implements** : [UriInterface](Thor_Http_UriInterface), [Stringable](Stringable)  
> **Namespace** : `Thor\Http\Uri`

Holds and manages an URI.

## Class constants

* `SCHEME_HTTP` = http
* `SCHEME_HTTPS` = https
* `SCHEME_FTP` = ftp
* `SCHEME_SSH` = ssh

## Static methods

* [fromGlobals](#fromGlobals)() : Creates and returns an URI from $_SERVER globals...
* [create](#create)() : Creates an URI from the specified string...

## Public methods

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

### `create()`
Creates an URI from the specified string.

#### Parameters

* `string $url`

#### Return type : `self|false`

<hr>


## Public methods

### `withScheme()`
#### Parameters

* `string $scheme`

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `withHost()`
#### Parameters

* `string $host`

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `withPort()`
#### Parameters

* `?int $port = null`

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `withPath()`
#### Parameters

* `string $path`

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `withQuery()`
#### Parameters

* `array $queryArguments`

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `withUserInfo()`
#### Parameters

* `string $user`
* `?string $password = null`

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `withFragment()`
#### Parameters

* `string $fragment`

#### Attributes

* `#[Pure()]`
#### Return type : `static`

<hr>

### `__toString()`
#### Attributes

* `#[Pure()]`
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
#### Attributes

* `#[Pure()]`
#### Return type : `string`

<hr>

### `getScheme()`
#### Return type : `string`

<hr>

### `getPort()`
#### Return type : `?int`

<hr>

### `getUserInfo()`
#### Attributes

* `#[Pure()]`
#### Return type : `string`

<hr>

### `getHost()`
#### Return type : `string`

<hr>


