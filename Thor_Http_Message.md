# Message `class`

> **FQN** : `Thor\Http\Message`  
> **Implements** : [MessageInterface](Thor_Http_MessageInterface)  

  Default base implementation of MessageInterface.

## Summary

### Public methods

* [__construct](#__construct)()
* [getProtocolVersion](#getProtocolVersion)() :  Retrieves the HTTP protocol version as a string...
* [withProtocolVersion](#withProtocolVersion)() :  Return an instance with the specified HTTP protocol version...
* [getHeaders](#getHeaders)() :  Retrieves all message header values...
* [getHeaderLine](#getHeaderLine)() :  Retrieves a comma-separated string of the values for a single header...
* [getHeader](#getHeader)() :  Retrieves a message header value by the given case-insensitive name...
* [hasHeader](#hasHeader)() :  Checks if a header exists by the given case-insensitive name...
* [withHeader](#withHeader)() :  Return an instance with the provided value replacing the specified header...
* [withAddedHeader](#withAddedHeader)() :  Return an instance with the specified header appended with the given value...
* [withoutHeader](#withoutHeader)() :  Return an instance without the specified header...
* [getBody](#getBody)() :  Gets the body of the message...
* [withBody](#withBody)() :  Return an instance with the specified message body...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version`
* `array` `$headers`
* [StreamInterface](Thor_Stream_StreamInterface) `$body`

<hr>

#### `getProtocolVersion()`
  Retrieves the HTTP protocol version as a string.  
 The string MUST contain only the HTTP version number (e.g., "1.1", "1.0").

##### Return type : [ProtocolVersion](Thor_Http_ProtocolVersion)

<hr>

#### `withProtocolVersion()`
  Return an instance with the specified HTTP protocol version.  
 The version string MUST contain only the HTTP version number (e.g.,  "1.1", "1.0").  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return an instance that has the  new protocol version.

##### Parameters

* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `getHeaders()`
  Retrieves all message header values.  
 The keys represent the header name as it will be sent over the wire, and  each value is an array of strings associated with the header.

      // Represent the headers as a string
      foreach ($message->getHeaders() as $name => $values) {
          echo $name . ": " . implode(", ", $values);
      }
      // Emit headers iteratively:
      foreach ($message->getHeaders() as $name => $values) {
          foreach ($values as $value) {
              header(sprintf('%s: %s', $name, $value), false);
          }
      }
  
 While header names are not case-sensitive, getHeaders() will preserve the  exact case in which headers were originally specified.

##### Return type : `array`

<hr>

#### `getHeaderLine()`
  Retrieves a comma-separated string of the values for a single header.  
 This method returns all of the header values of the given  case-insensitive header name as a string concatenated together using  a comma.  
 NOTE: Not all header values may be appropriately represented using  comma concatenation. For such headers, use getHeader() instead  and supply your own delimiter when concatenating.  
 If the header does not appear in the message, this method MUST return  an empty string.

##### Parameters

* `string` `$name`

##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>

#### `getHeader()`
  Retrieves a message header value by the given case-insensitive name.  
 This method returns an array of all the header values of the given  case-insensitive header name.  
 If the header does not appear in the message, this method MUST return an  empty array.

##### Parameters

* `string` `$name`

##### Attributes

* `#[Pure()]`
##### Return type : `array`

<hr>

#### `hasHeader()`
  Checks if a header exists by the given case-insensitive name.

##### Parameters

* `string` `$name`

##### Return type : `bool`

<hr>

#### `withHeader()`
  Return an instance with the provided value replacing the specified header.  
 While header names are case-insensitive, the casing of the header will  be preserved by this function, and returned from getHeaders().  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return an instance that has the  new and/or updated header and value.

##### Parameters

* `string` `$name`
* `array`|`string` `$value`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `withAddedHeader()`
  Return an instance with the specified header appended with the given value.  
 Existing values for the specified header will be maintained. The new  value(s) will be appended to the existing list. If the header did not  exist previously, it will be added.  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return an instance that has the  new header and/or value.

##### Parameters

* `string` `$name`
* `array`|`string` `$value`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>

#### `withoutHeader()`
  Return an instance without the specified header.  
 Header resolution MUST be done without case-sensitivity.  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return an instance that removes  the named header.

##### Parameters

* `string` `$name`

##### Return type : `static`

<hr>

#### `getBody()`
  Gets the body of the message.

##### Return type : [StreamInterface](Thor_Stream_StreamInterface)

<hr>

#### `withBody()`
  Return an instance with the specified message body.  
 The body MUST be a StreamInterface object.  
 This method MUST be implemented in such a way as to retain the  immutability of the message, and MUST return a new instance that has the  new body stream.

##### Parameters

* [StreamInterface](Thor_Stream_StreamInterface) `$body`

##### Attributes

* `#[Pure()]`
##### Return type : `static`

<hr>


