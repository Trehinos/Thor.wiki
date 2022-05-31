# ResponseFactory `final class`

**Namespace** : `Thor\Http\Response\ResponseFactory`

A factory to create standard Responses...
## Static methods

* [json](#json)() : Generates a custom JSON Response from specified data...
* [text](#text)() : Generates a custom plain text response...
* [html](#html)() : Generates a custom HTML response...
* [ok](#ok)() : 200 OK
  OK response but respond with no content...
* [created](#created)() : 201 CREATED
  OK response, a resource has been created and the response wil...
* [accepted](#accepted)() : 202 ACCEPTED
  OK response but still processing...
* [noContent](#noContent)() : 204 NO CONTENT
  OK response but respond with no content...
* [resetContent](#resetContent)() : 205 RESET CONTENT
  OK response with no content but tell the user agent to ...
* [moved](#moved)() : 301 MOVED PERMANENTLY
  The resource has been moved permanently with no gua...
* [found](#found)() : 302 FOUND
  Used for a temporary redirect with no guaranties on the method ...
* [seeOther](#seeOther)() : 303 SEE OTHER
  Used for redirection after a PUT or POST operation...
* [notModified](#notModified)() : 304 NOT MODIFIED
  The resource has not changed...
* [temporaryRedirect](#temporaryRedirect)() : 307 TEMPORARY REDIRECT
  Used for a temporary redirect with guaranties on t...
* [permanentRedirect](#permanentRedirect)() : 308 PERMANENT REDIRECT
  Used for a permanent redirect with guaranties on t...
* [badRequest](#badRequest)() : 400 BAD REQUEST
  Signal to the client that the request contains some clien...
* [unauthorized](#unauthorized)() : 401 UNAUTHORIZED
  "Unauthenticated"...
* [forbidden](#forbidden)() : 403 FORBIDDEN
  Signal to the client that the user has not the permission t...
* [notFound](#notFound)() : 404 NOT FOUND
  Signal to the client that the resource is not found at this...
* [methodNotAllowed](#methodNotAllowed)() : 405 METHOD NOT ALLOWED
  Used to signal to a client that the request method...
* [conflict](#conflict)() : 409 CONFLICT
  Used to signal to a client that the request generate conflic...
* [internalServerError](#internalServerError)() : 500 INTERNAL SERVER ERROR
  Indicates that the server encountered an unexpe...
* [notImplemented](#notImplemented)() : 501 NOT IMPLEMENTED
  Indicates that the server does not support the functi...
* [serviceUnavailable](#serviceUnavailable)() : 503 SERVICE UNAVAILABLE
  Indicates that the server is not ready to respond...

## Public methods

* [json](#json)() : Generates a custom JSON Response from specified data...
* [text](#text)() : Generates a custom plain text response...
* [html](#html)() : Generates a custom HTML response...
* [ok](#ok)() : 200 OK
  OK response but respond with no content...
* [created](#created)() : 201 CREATED
  OK response, a resource has been created and the response wil...
* [accepted](#accepted)() : 202 ACCEPTED
  OK response but still processing...
* [noContent](#noContent)() : 204 NO CONTENT
  OK response but respond with no content...
* [resetContent](#resetContent)() : 205 RESET CONTENT
  OK response with no content but tell the user agent to ...
* [moved](#moved)() : 301 MOVED PERMANENTLY
  The resource has been moved permanently with no gua...
* [found](#found)() : 302 FOUND
  Used for a temporary redirect with no guaranties on the method ...
* [seeOther](#seeOther)() : 303 SEE OTHER
  Used for redirection after a PUT or POST operation...
* [notModified](#notModified)() : 304 NOT MODIFIED
  The resource has not changed...
* [temporaryRedirect](#temporaryRedirect)() : 307 TEMPORARY REDIRECT
  Used for a temporary redirect with guaranties on t...
* [permanentRedirect](#permanentRedirect)() : 308 PERMANENT REDIRECT
  Used for a permanent redirect with guaranties on t...
* [badRequest](#badRequest)() : 400 BAD REQUEST
  Signal to the client that the request contains some clien...
* [unauthorized](#unauthorized)() : 401 UNAUTHORIZED
  "Unauthenticated"...
* [forbidden](#forbidden)() : 403 FORBIDDEN
  Signal to the client that the user has not the permission t...
* [notFound](#notFound)() : 404 NOT FOUND
  Signal to the client that the resource is not found at this...
* [methodNotAllowed](#methodNotAllowed)() : 405 METHOD NOT ALLOWED
  Used to signal to a client that the request method...
* [conflict](#conflict)() : 409 CONFLICT
  Used to signal to a client that the request generate conflic...
* [internalServerError](#internalServerError)() : 500 INTERNAL SERVER ERROR
  Indicates that the server encountered an unexpe...
* [notImplemented](#notImplemented)() : 501 NOT IMPLEMENTED
  Indicates that the server does not support the functi...
* [serviceUnavailable](#serviceUnavailable)() : 503 SERVICE UNAVAILABLE
  Indicates that the server is not ready to respond...

## Static methods

### `json()`
Generates a custom JSON Response from specified data.

#### Parameters

* `mixed $data`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `text()`
Generates a custom plain text response.

#### Parameters

* `string $body`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `html()`
Generates a custom HTML response.

#### Parameters

* `string $body`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `ok()`
200 OK

OK response but respond with no content.

#### Parameters

* `string $body = ""`
* `array $headers = []`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `created()`
201 CREATED

OK response, a resource has been created and the response will point it.

#### Parameters

* `string $location`
* `string $etag = ""`
* `?DateTimeInterface $lastModified = (...)`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `accepted()`
202 ACCEPTED

OK response but still processing.

The payload MAY describe the request's status and point a status monitor.

#### Parameters

* `string $payload = ""`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `noContent()`
204 NO CONTENT

OK response but respond with no content.

#### Return type : `Thor\Http\Response\Response`

<hr>

### `resetContent()`
205 RESET CONTENT

OK response with no content but tell the user agent to reload the resource.

#### Return type : `Thor\Http\Response\Response`

<hr>

### `moved()`
301 MOVED PERMANENTLY

The resource has been moved permanently with no guaranty on the method and body idempotence.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `found()`
302 FOUND

Used for a temporary redirect with no guaranties on the method and body idempotence.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `seeOther()`
303 SEE OTHER

Used for redirection after a PUT or POST operation.

Always redirect to a GET request.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `notModified()`
304 NOT MODIFIED

The resource has not changed.

Always redirect to a GET request.

#### Parameters

* `?Thor\Http\UriInterface $contentLocation = null`
* `string $eTag = ""`
* `DateTimeInterface $date = (...)`
* `string $cacheControl = "no-cache"`
* `?DateInterval $expires = null`
* `array|string $vary = "*"`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `temporaryRedirect()`
307 TEMPORARY REDIRECT

Used for a temporary redirect with guaranties on the method and body idempotence.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `permanentRedirect()`
308 PERMANENT REDIRECT

Used for a permanent redirect with guaranties on the method and body idempotence.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `badRequest()`
400 BAD REQUEST

Signal to the client that the request contains some client's errors (syntax, message, etc.)

#### Parameters

* `string $message = ""`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `unauthorized()`
401 UNAUTHORIZED

"Unauthenticated". MUST provide a way to authenticate.

#### Parameters

* `string $type`
* `?string $realm = null`
* `bool $utf8 = true`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `forbidden()`
403 FORBIDDEN

Signal to the client that the user has not the permission to access the resource.

#### Return type : `Thor\Http\Response\Response`

<hr>

### `notFound()`
404 NOT FOUND

Signal to the client that the resource is not found at this Uri.

#### Parameters

* `string $message = ""`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `methodNotAllowed()`
405 METHOD NOT ALLOWED

Used to signal to a client that the request method is not valid for this resource.

#### Parameters

* `array|string $allow`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `conflict()`
409 CONFLICT

Used to signal to a client that the request generate conflict with the current state of the server.

#### Parameters

* `string $payload`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `internalServerError()`
500 INTERNAL SERVER ERROR

Indicates that the server encountered an unexpected condition.

#### Parameters

* `string $payload = ""`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `notImplemented()`
501 NOT IMPLEMENTED

Indicates that the server does not support the functionality to fulfill the request.

#### Return type : `Thor\Http\Response\Response`

<hr>

### `serviceUnavailable()`
503 SERVICE UNAVAILABLE

Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

#### Parameters

* `DateTimeInterface|int $retryAfter`

#### Return type : `Thor\Http\Response\Response`

<hr>


## Public methods

### `json()`
Generates a custom JSON Response from specified data.

#### Parameters

* `mixed $data`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `text()`
Generates a custom plain text response.

#### Parameters

* `string $body`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `html()`
Generates a custom HTML response.

#### Parameters

* `string $body`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `Thor\Http\ProtocolVersion $version = (...)`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `ok()`
200 OK

OK response but respond with no content.

#### Parameters

* `string $body = ""`
* `array $headers = []`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `created()`
201 CREATED

OK response, a resource has been created and the response will point it.

#### Parameters

* `string $location`
* `string $etag = ""`
* `?DateTimeInterface $lastModified = (...)`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `accepted()`
202 ACCEPTED

OK response but still processing.

The payload MAY describe the request's status and point a status monitor.

#### Parameters

* `string $payload = ""`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `noContent()`
204 NO CONTENT

OK response but respond with no content.

#### Return type : `Thor\Http\Response\Response`

<hr>

### `resetContent()`
205 RESET CONTENT

OK response with no content but tell the user agent to reload the resource.

#### Return type : `Thor\Http\Response\Response`

<hr>

### `moved()`
301 MOVED PERMANENTLY

The resource has been moved permanently with no guaranty on the method and body idempotence.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `found()`
302 FOUND

Used for a temporary redirect with no guaranties on the method and body idempotence.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `seeOther()`
303 SEE OTHER

Used for redirection after a PUT or POST operation.

Always redirect to a GET request.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `notModified()`
304 NOT MODIFIED

The resource has not changed.

Always redirect to a GET request.

#### Parameters

* `?Thor\Http\UriInterface $contentLocation = null`
* `string $eTag = ""`
* `DateTimeInterface $date = (...)`
* `string $cacheControl = "no-cache"`
* `?DateInterval $expires = null`
* `array|string $vary = "*"`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `temporaryRedirect()`
307 TEMPORARY REDIRECT

Used for a temporary redirect with guaranties on the method and body idempotence.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `permanentRedirect()`
308 PERMANENT REDIRECT

Used for a permanent redirect with guaranties on the method and body idempotence.

#### Parameters

* `Thor\Http\UriInterface $uri`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `badRequest()`
400 BAD REQUEST

Signal to the client that the request contains some client's errors (syntax, message, etc.)

#### Parameters

* `string $message = ""`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `unauthorized()`
401 UNAUTHORIZED

"Unauthenticated". MUST provide a way to authenticate.

#### Parameters

* `string $type`
* `?string $realm = null`
* `bool $utf8 = true`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `forbidden()`
403 FORBIDDEN

Signal to the client that the user has not the permission to access the resource.

#### Return type : `Thor\Http\Response\Response`

<hr>

### `notFound()`
404 NOT FOUND

Signal to the client that the resource is not found at this Uri.

#### Parameters

* `string $message = ""`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `methodNotAllowed()`
405 METHOD NOT ALLOWED

Used to signal to a client that the request method is not valid for this resource.

#### Parameters

* `array|string $allow`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `conflict()`
409 CONFLICT

Used to signal to a client that the request generate conflict with the current state of the server.

#### Parameters

* `string $payload`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `internalServerError()`
500 INTERNAL SERVER ERROR

Indicates that the server encountered an unexpected condition.

#### Parameters

* `string $payload = ""`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `notImplemented()`
501 NOT IMPLEMENTED

Indicates that the server does not support the functionality to fulfill the request.

#### Return type : `Thor\Http\Response\Response`

<hr>

### `serviceUnavailable()`
503 SERVICE UNAVAILABLE

Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

#### Parameters

* `DateTimeInterface|int $retryAfter`

#### Return type : `Thor\Http\Response\Response`

<hr>


