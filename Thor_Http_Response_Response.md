# Response `class`

> **FQN** : `Thor\Http\Response\Response`  
> **Extends** : [Message](Thor_Http_Message)  
> **Implements** : [MessageInterface](Thor_Http_MessageInterface), [ResponseInterface](Thor_Http_Response_ResponseInterface)  

  Describes a Response of an HTTP Request.

## Summary

### Static methods

* [create](#create)() :  Creates a new Response with default parameters...
* [createFromStatus](#createFromStatus)() :  Creates a Response from its status...

### Public methods

* [__construct](#__construct)()
* [getRaw](#getRaw)() :  Gets the string corresponding the current request...
* [getStatusCode](#getStatusCode)() :  Gets the response status code...
* [withStatus](#withStatus)() :  Return an instance with the specified status code and, optionally, reason ...
* [getReasonPhrase](#getReasonPhrase)() :  Gets the response reason phrase associated with the status code...
* [getStatus](#getStatus)() :  Gets the response status...

## Details

### Static methods

#### `create()`
  Creates a new Response with default parameters.

##### Parameters

* `string` `$body`
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status = (...)`
* `array` `$headers = []`
* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version = (...)`

##### Return type : `self`

<hr>

#### `createFromStatus()`
  Creates a Response from its status.  
 The body will be filled with the reason phrase corresponding the status.

##### Parameters

* [HttpStatus](Thor_Http_Response_HttpStatus) `$status`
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
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status`

##### Attributes

* `#[Pure()]`
<hr>

#### `getRaw()`
  Gets the string corresponding the current request.

##### Return type : `string`

<hr>

#### `getStatusCode()`
  Gets the response status code.  
 The status code is a 3-digit integer result code of the server's attempt  to understand and satisfy the request.

##### Return type : `int`

<hr>

#### `withStatus()`
  Return an instance with the specified status code and, optionally, reason phrase.  
 If no reason phrase is specified, implementations MAY choose to default  to the RFC 7231 or IANA recommended reason phrase for the response's  status code.  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return an instance that has the  updated status and reason phrase.

##### Parameters

* [HttpStatus](Thor_Http_Response_HttpStatus) `$status`

##### Return type : `static`

<hr>

#### `getReasonPhrase()`
  Gets the response reason phrase associated with the status code.  
 Because a reason phrase is not a required element in a response  status line, the reason phrase value MAY be null. Implementations MAY  choose to return the default RFC 7231 recommended reason phrase (or those  listed in the IANA HTTP Status Code Registry) for the response's  status code.

##### Return type : `string`

<hr>

#### `getStatus()`
  Gets the response status.

##### Return type : [HttpStatus](Thor_Http_Response_HttpStatus)

<hr>


