# Request `class`

> **FQN** : `Thor\Http\Request\Request`  
> **Extends** : [Message](Thor_Http_Message)  
> **Implements** : [MessageInterface](Thor_Http_MessageInterface), [RequestInterface](Thor_Http_Request_RequestInterface)  

  Describes a base HTTP Request.  
 This class is not attended to be instantiated directly in any project.

## Summary

### Static methods

* [create](#create)() :  Creates a new Request with some parameters as optionals...

### Public methods

* [__construct](#__construct)()
* [getRaw](#getRaw)() :  Gets the string corresponding the current request...
* [getRequestTarget](#getRequestTarget)() :  Retrieves the message's request target...
* [withRequestTarget](#withRequestTarget)() :  Return an instance with the specific request-target...
* [getMethod](#getMethod)() :  Retrieves the HTTP method of the request...
* [withMethod](#withMethod)() :  Return an instance with the provided HTTP method...
* [getUri](#getUri)() :  Retrieves the URI instance...
* [withUri](#withUri)() :  Returns an instance with the provided URI...

## Details

### Static methods

#### `create()`
  Creates a new Request with some parameters as optionals.

##### Parameters

* [HttpMethod](Thor_Http_Request_HttpMethod) `$method`
* [UriInterface](thor_Http_UriInterface) `$target`
* `string` `$data = ""`
* `array` `$headers = []`
* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version = (...)`

##### Return type : `self`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version`
* `array` `$headers`
* [StreamInterface](Thor_Stream_StreamInterface) `$body`
* [HttpMethod](Thor_Http_Request_HttpMethod) `$method`
* [UriInterface](thor_Http_UriInterface) `$target`

##### Attributes

* `#[Pure()]`
<hr>

#### `getRaw()`
  Gets the string corresponding the current request.

##### Return type : `string`

<hr>

#### `getRequestTarget()`
  Retrieves the message's request target.  
 Retrieves the message's request-target either as it will appear (for  clients), as it appeared at request (for servers), or as it was  specified for the instance (see withRequestTarget()).  
 In most cases, this will be the origin-form of the composed URI,  unless a value was provided to the concrete implementation (see  withRequestTarget() below).  
 If no URI is available, and no request-target has been specifically  provided, this method MUST return the string "/".

##### Return type : `string`

<hr>

#### `withRequestTarget()`
  Return an instance with the specific request-target.  
 If the request needs a non-origin-form request-target — e.g., for  specifying an absolute-form, authority-form, or asterisk-form —  this method may be used to create an instance with the specified  request-target, verbatim.  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return an instance that has the  changed request target.

##### Parameters

* `string` `$requestTarget`

##### Return type : `static`

<hr>

#### `getMethod()`
  Retrieves the HTTP method of the request.

##### Return type : [HttpMethod](Thor_Http_Request_HttpMethod)

<hr>

#### `withMethod()`
  Return an instance with the provided HTTP method.  
 While HTTP method names are typically all uppercase characters, HTTP  method names are case-sensitive and thus implementations SHOULD NOT  modify the given string.  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return an instance that has the  changed request method.

##### Parameters

* [HttpMethod](Thor_Http_Request_HttpMethod) `$method`

##### Return type : `static`

<hr>

#### `getUri()`
  Retrieves the URI instance.  
 This method MUST return a UriInterface instance.

##### Return type : [UriInterface](thor_Http_UriInterface)

<hr>

#### `withUri()`
  Returns an instance with the provided URI.  
 This method MUST update the Host header of the returned request by  default if the URI contains a host component. If the URI does not  contain a host component, any pre-existing Host header MUST be carried  over to the returned request.  
 You can opt-in to preserving the original state of the Host header by  setting `$preserveHost` to `true`. When `$preserveHost` is set to  `true`, this method interacts with the Host header in the following ways:  
 - If the Host header is missing or empty, and the new URI contains

    a host component, this method MUST update the Host header in the returned
    request.
  - If the Host header is missing or empty, and the new URI does not contain a

    host component, this method MUST NOT update the Host header in the returned
    request.
  - If a Host header is present and non-empty, this method MUST NOT update

    the Host header in the returned request.
  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return an instance that has the  new UriInterface instance.

##### Parameters

* [UriInterface](thor_Http_UriInterface) `$uri`
* `bool` `$preserveHost = false`

##### Return type : `static`

<hr>


