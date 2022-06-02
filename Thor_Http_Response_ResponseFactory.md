# ResponseFactory `final class`

> **FQN** : `Thor\Http\Response\ResponseFactory`  

  A factory to create standard Responses.

## Summary

### Static methods

* [json](#json)() :  Generates a custom JSON Response from specified data...
* [text](#text)() :  Generates a custom plain text response...
* [html](#html)() :  Generates a custom HTML response...
* [ok](#ok)() :  200 OK   OK response but respond with no content...
* [created](#created)() :  201 CREATED   OK response, a resource has been created and the response wi...
* [accepted](#accepted)() :  202 ACCEPTED   OK response but still processing...
* [noContent](#noContent)() :  204 NO CONTENT   OK response but respond with no content...
* [resetContent](#resetContent)() :  205 RESET CONTENT   OK response with no content but tell the user agent to...
* [moved](#moved)() :  301 MOVED PERMANENTLY   The resource has been moved permanently with no gu...
* [found](#found)() :  302 FOUND   Used for a temporary redirect with no guaranties on the method...
* [seeOther](#seeOther)() :  303 SEE OTHER   Used for redirection after a PUT or POST operation...
* [notModified](#notModified)() :  304 NOT MODIFIED   The resource has not changed...
* [temporaryRedirect](#temporaryRedirect)() :  307 TEMPORARY REDIRECT   Used for a temporary redirect with guaranties on ...
* [permanentRedirect](#permanentRedirect)() :  308 PERMANENT REDIRECT   Used for a permanent redirect with guaranties on ...
* [badRequest](#badRequest)() :  400 BAD REQUEST   Signal to the client that the request contains some clie...
* [unauthorized](#unauthorized)() :  401 UNAUTHORIZED   "Unauthenticated"...
* [forbidden](#forbidden)() :  403 FORBIDDEN   Signal to the client that the user has not the permission ...
* [notFound](#notFound)() :  404 NOT FOUND   Signal to the client that the resource is not found at thi...
* [methodNotAllowed](#methodNotAllowed)() :  405 METHOD NOT ALLOWED   Used to signal to a client that the request metho...
* [conflict](#conflict)() :  409 CONFLICT   Used to signal to a client that the request generate confli...
* [internalServerError](#internalServerError)() :  500 INTERNAL SERVER ERROR   Indicates that the server encountered an unexp...
* [notImplemented](#notImplemented)() :  501 NOT IMPLEMENTED   Indicates that the server does not support the funct...
* [serviceUnavailable](#serviceUnavailable)() :  503 SERVICE UNAVAILABLE   Indicates that the server is not ready to respon...

## Details

### Static methods

#### `json()`
  Generates a custom JSON Response from specified data.

##### Parameters

* `mixed` `$data`
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status = (...)`
* `array` `$headers = []`
* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version = (...)`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `text()`
  Generates a custom plain text response.

##### Parameters

* `string` `$body`
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status = (...)`
* `array` `$headers = []`
* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version = (...)`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `html()`
  Generates a custom HTML response.

##### Parameters

* `string` `$body`
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status = (...)`
* `array` `$headers = []`
* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version = (...)`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `ok()`
  200 OK  
 OK response but respond with no content.

##### Parameters

* `string` `$body = ""`
* `array` `$headers = []`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `created()`
  201 CREATED  
 OK response, a resource has been created and the response will point it.

##### Parameters

* `string` `$location`
* `string` `$etag = ""`
* `?DateTimeInterface` `$lastModified = (...)`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `accepted()`
  202 ACCEPTED  
 OK response but still processing.  
 The payload MAY describe the request's status and point a status monitor.

##### Parameters

* `string` `$payload = ""`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `noContent()`
  204 NO CONTENT  
 OK response but respond with no content.

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `resetContent()`
  205 RESET CONTENT  
 OK response with no content but tell the user agent to reload the resource.

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `moved()`
  301 MOVED PERMANENTLY  
 The resource has been moved permanently with no guaranty on the method and body idempotence.

##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `found()`
  302 FOUND  
 Used for a temporary redirect with no guaranties on the method and body idempotence.

##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `seeOther()`
  303 SEE OTHER  
 Used for redirection after a PUT or POST operation.  
 Always redirect to a GET request.

##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `notModified()`
  304 NOT MODIFIED  
 The resource has not changed.  
 Always redirect to a GET request.

##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$contentLocation = null`
* `string` `$eTag = ""`
* `DateTimeInterface` `$date = (...)`
* `string` `$cacheControl = "no-cache"`
* `?DateInterval` `$expires = null`
* `array`|`string` `$vary = "*"`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `temporaryRedirect()`
  307 TEMPORARY REDIRECT  
 Used for a temporary redirect with guaranties on the method and body idempotence.

##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `permanentRedirect()`
  308 PERMANENT REDIRECT  
 Used for a permanent redirect with guaranties on the method and body idempotence.

##### Parameters

* [UriInterface](Thor_Http_UriInterface) `$uri`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `badRequest()`
  400 BAD REQUEST  
 Signal to the client that the request contains some client's errors (syntax, message, etc.)

##### Parameters

* `string` `$message = ""`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `unauthorized()`
  401 UNAUTHORIZED  
 "Unauthenticated". MUST provide a way to authenticate.

##### Parameters

* `string` `$type`
* `?string` `$realm = null`
* `bool` `$utf8 = true`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `forbidden()`
  403 FORBIDDEN  
 Signal to the client that the user has not the permission to access the resource.

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `notFound()`
  404 NOT FOUND  
 Signal to the client that the resource is not found at this Uri.

##### Parameters

* `string` `$message = ""`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `methodNotAllowed()`
  405 METHOD NOT ALLOWED  
 Used to signal to a client that the request method is not valid for this resource.

##### Parameters

* `array`|`string` `$allow`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `conflict()`
  409 CONFLICT  
 Used to signal to a client that the request generate conflict with the current state of the server.

##### Parameters

* `string` `$payload`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `internalServerError()`
  500 INTERNAL SERVER ERROR  
 Indicates that the server encountered an unexpected condition.

##### Parameters

* `string` `$payload = ""`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `notImplemented()`
  501 NOT IMPLEMENTED  
 Indicates that the server does not support the functionality to fulfill the request.

##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `serviceUnavailable()`
  503 SERVICE UNAVAILABLE  
 Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

##### Parameters

* `DateTimeInterface`|`int` `$retryAfter`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>


