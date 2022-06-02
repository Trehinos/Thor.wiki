# Uri `class`

> **FQN** : `Thor\Http\Uri`  
> **Implements** : [UriInterface](Thor_Http_UriInterface), `Stringable`  

  Holds and manages an URI.

## Summary

### Class constants

* `SCHEME_HTTP` = 'http'
* `SCHEME_HTTPS` = 'https'
* `SCHEME_FTP` = 'ftp'
* `SCHEME_SSH` = 'ssh'

### Static methods

* [fromGlobals](#fromGlobals)() :  Creates and returns an URI from $_SERVER globals...
* [create](#create)() :  Creates an URI from the specified string...

### Public methods

* [withScheme](#withScheme)() :  Return an instance with the specified scheme...
* [withHost](#withHost)() :  Return an instance with the specified host...
* [withPort](#withPort)() :  Return an instance with the specified port...
* [withPath](#withPath)() :  Return an instance with the specified path...
* [withQuery](#withQuery)() :  Return an instance with the specified query string...
* [withUserInfo](#withUserInfo)() :  Return an instance with the specified user information...
* [withFragment](#withFragment)() :  Return an instance with the specified URI fragment...
* [__toString](#__toString)() :  Return the string representation as a URI reference...
* [getQuery](#getQuery)() :  Retrieve the query string of the URI...
* [getFragment](#getFragment)() :  Retrieve the fragment component of the URI...
* [getPath](#getPath)() :  Retrieve the path component of the URI...
* [getAuthority](#getAuthority)() :  Retrieve the authority component of the URI...
* [getScheme](#getScheme)() :  Retrieve the scheme component of the URI...
* [getPort](#getPort)() :  Retrieve the port component of the URI...
* [getUserInfo](#getUserInfo)() :  Retrieve the user information component of the URI...
* [getHost](#getHost)() :  Retrieve the host component of the URI...

## Details

### Static methods

#### `fromGlobals()`
  Creates and returns an URI from $_SERVER globals.

##### Return type : [UriInterface](Thor_Http_UriInterface)

<hr>

#### `create()`
  Creates an URI from the specified string.

##### Parameters

* `string` `$url`

##### Return type : `self`|`false`

<hr>


### Public methods

#### `withScheme()`
  Return an instance with the specified scheme.  
 This method MUST retain the state of the current instance, and return  an instance that contains the specified scheme.  
 Implementations MUST support the schemes "http" and "https" case  insensitively, and MAY accommodate other schemes if required.  
 An empty scheme is equivalent to removing the scheme.

##### Parameters

* `string` `$scheme`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `withHost()`
  Return an instance with the specified host.  
 This method MUST retain the state of the current instance, and return  an instance that contains the specified host.  
 An empty host value is equivalent to removing the host.

##### Parameters

* `string` `$host`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `withPort()`
  Return an instance with the specified port.  
 This method MUST retain the state of the current instance, and return  an instance that contains the specified port.  
 Implementations MUST raise an exception for ports outside the  established TCP and UDP port ranges.  
 A null value provided for the port is equivalent to removing the port  information.

##### Parameters

* `?int` `$port = null`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `withPath()`
  Return an instance with the specified path.  
 This method MUST retain the state of the current instance, and return  an instance that contains the specified path.  
 The path can either be empty or absolute (starting with a slash) or  rootless (not starting with a slash). Implementations MUST support all  three syntaxes.  
 If the path is intended to be domain-relative rather than path relative then  it must begin with a slash ("/"). Paths not starting with a slash ("/")  are assumed to be relative to some base path known to the application or  consumer.  
 Users can provide both encoded and decoded path characters.  Implementations ensure the correct encoding as outlined in getPath().

##### Parameters

* `string` `$path`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `withQuery()`
  Return an instance with the specified query string.  
 This method MUST retain the state of the current instance, and return  an instance that contains the specified query string.

##### Parameters

* `array` `$queryArguments`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `withUserInfo()`
  Return an instance with the specified user information.  
 This method MUST retain the state of the current instance, and return  an instance that contains the specified user information.  
 Password is optional, but the user information MUST include the  user; an empty string for the user is equivalent to removing user  information.

##### Parameters

* `string` `$user`
* `?string` `$password = null`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `withFragment()`
  Return an instance with the specified URI fragment.  
 This method MUST retain the state of the current instance, and return  an instance that contains the specified URI fragment.  
 Users can provide both encoded and decoded fragment characters.  Implementations ensure the correct encoding as outlined in getFragment().  
 An empty fragment value is equivalent to removing the fragment.

##### Parameters

* `string` `$fragment`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `__toString()`
  Return the string representation as a URI reference.  
 Depending on which components of the URI are present, the resulting  string is either a full URI or relative reference according to RFC 3986,  Section 4.1. The method concatenates the various components of the URI,  using the appropriate delimiters:  
 - If a scheme is present, it MUST be suffixed by ":".  - If an authority is present, it MUST be prefixed by "//".  - The path can be concatenated without delimiters. But there are two

    cases where the path has to be adjusted to make the URI reference
    valid as PHP does not allow to throw an exception in __toString():
      - If the path is rootless and an authority is present, the path MUST
        be prefixed by "/".
      - If the path is starting with more than one "/" and no authority is
        present, the starting slashes MUST be reduced to one.
  - If a query is present, it MUST be prefixed by "?".  - If a fragment is present, it MUST be prefixed by "#".

##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>

#### `getQuery()`
  Retrieve the query string of the URI.  
 If no query string is present, this method MUST return an empty string.  
 The leading "?" character is not part of the query and MUST NOT be  added.  
 The value returned MUST be percent-encoded, but MUST NOT double-encode  any characters. To determine what characters to encode, please refer to  RFC 3986, Sections 2 and 3.4.  
 As an example, if a value in a key/value pair of the query string should  include an ampersand ("&") not intended as a delimiter between values,  that value MUST be passed in encoded form (e.g., "%26") to the instance.

##### Return type : `string`

<hr>

#### `getFragment()`
  Retrieve the fragment component of the URI.  
 If no fragment is present, this method MUST return an empty string.  
 The leading "#" character is not part of the fragment and MUST NOT be  added.  
 The value returned MUST be percent-encoded, but MUST NOT double-encode  any characters. To determine what characters to encode, please refer to  RFC 3986, Sections 2 and 3.5.

##### Return type : `string`

<hr>

#### `getPath()`
  Retrieve the path component of the URI.  
 The path can either be empty or absolute (starting with a slash) or  rootless (not starting with a slash). Implementations MUST support all  three syntaxes.  
 Normally, the empty path "" and absolute path "/" are considered equal as  defined in RFC 7230 Section 2.7.3. But this method MUST NOT automatically  do this normalization because in contexts with a trimmed base path, e.g.  the front controller, this difference becomes significant. It's the task  of the user to handle both "" and "/".  
 The value returned MUST be percent-encoded, but MUST NOT double-encode  any characters. To determine what characters to encode, please refer to  RFC 3986, Sections 2 and 3.3.  
 As an example, if the value should include a slash ("/") not intended as  delimiter between path segments, that value MUST be passed in encoded  form (e.g., "%2F") to the instance.

##### Return type : `string`

<hr>

#### `getAuthority()`
  Retrieve the authority component of the URI.  
 If no authority information is present, this method MUST return an empty  string.  
 The authority syntax of the URI is:  
 <pre>  [user-info@]host[:port]  </pre>  
 If the port component is not set or is the standard port for the current  scheme, it SHOULD NOT be included.

##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>

#### `getScheme()`
  Retrieve the scheme component of the URI.  
 If no scheme is present, this method MUST return an empty string.  
 The value returned MUST be normalized to lowercase, per RFC 3986  Section 3.1.  
 The trailing ":" character is not part of the scheme and MUST NOT be  added.

##### Return type : `string`

<hr>

#### `getPort()`
  Retrieve the port component of the URI.  
 If a port is present, and it is non-standard for the current scheme,  this method MUST return it as an integer. If the port is the standard port  used with the current scheme, this method SHOULD return null.  
 If no port is present, and no scheme is present, this method MUST return  a null value.  
 If no port is present, but a scheme is present, this method MAY return  the standard port for that scheme, but SHOULD return null.

##### Return type : `?int`

<hr>

#### `getUserInfo()`
  Retrieve the user information component of the URI.  
 If no user information is present, this method MUST return an empty  string.  
 If a user is present in the URI, this will return that value;  additionally, if the password is also present, it will be appended to the  user value, with a colon (":") separating the values.  
 The trailing "@" character is not part of the user information and MUST  NOT be added.

##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>

#### `getHost()`
  Retrieve the host component of the URI.  
 If no host is present, this method MUST return an empty string.  
 The value returned MUST be normalized to lowercase, per RFC 3986  Section 3.2.2.

##### Return type : `string`

<hr>


