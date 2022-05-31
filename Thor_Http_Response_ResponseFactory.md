# ResponseFactory `final class`

**Namesepace** : `Thor\Http\Response\ResponseFactory`

A factory to create standard Responses.

## Static methods

### function json()
Generates a custom JSON Response from specified data.

#### Parameters

* mixed $data
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

Thor\Http\Response\Response### function text()
Generates a custom plain text response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

Thor\Http\Response\Response### function html()
Generates a custom HTML response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

Thor\Http\Response\Response### function ok()
200 OK

OK response but respond with no content.

#### Parameters

* string $body = ""
* array $headers = []

#### Return type

Thor\Http\Response\Response### function created()
201 CREATED

OK response, a resource has been created and the response will point it.

#### Parameters

* string $location
* string $etag = ""
* ?DateTimeInterface $lastModified = (not string)

#### Return type

Thor\Http\Response\Response### function accepted()
202 ACCEPTED

OK response but still processing.

The payload MAY describe the request's status and point a status monitor.

#### Parameters

* string $payload = ""

#### Return type

Thor\Http\Response\Response### function noContent()
204 NO CONTENT

OK response but respond with no content.

#### Return type

Thor\Http\Response\Response### function resetContent()
205 RESET CONTENT

OK response with no content but tell the user agent to reload the resource.

#### Return type

Thor\Http\Response\Response### function moved()
301 MOVED PERMANENTLY

The resource has been moved permanently with no guaranty on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function found()
302 FOUND

Used for a temporary redirect with no guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function seeOther()
303 SEE OTHER

Used for redirection after a PUT or POST operation.

Always redirect to a GET request.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function notModified()
304 NOT MODIFIED

The resource has not changed.

Always redirect to a GET request.

#### Parameters

* ?Thor\Http\UriInterface $contentLocation = null
* string $eTag = ""
* DateTimeInterface $date = (not string)
* string $cacheControl = "no-cache"
* ?DateInterval $expires = null
* array|string $vary = "*"

#### Return type

Thor\Http\Response\Response### function temporaryRedirect()
307 TEMPORARY REDIRECT

Used for a temporary redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function permanentRedirect()
308 PERMANENT REDIRECT

Used for a permanent redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function badRequest()
400 BAD REQUEST

Signal to the client that the request contains some client's errors (syntax, message, etc.)

#### Parameters

* string $message = ""

#### Return type

Thor\Http\Response\Response### function unauthorized()
401 UNAUTHORIZED

"Unauthenticated". MUST provide a way to authenticate.

#### Parameters

* string $type
* ?string $realm = null
* bool $utf8 = true

#### Return type

Thor\Http\Response\Response### function forbidden()
403 FORBIDDEN

Signal to the client that the user has not the permission to access the resource.

#### Return type

Thor\Http\Response\Response### function notFound()
404 NOT FOUND

Signal to the client that the resource is not found at this Uri.

#### Parameters

* string $message = ""

#### Return type

Thor\Http\Response\Response### function methodNotAllowed()
405 METHOD NOT ALLOWED

Used to signal to a client that the request method is not valid for this resource.

#### Parameters

* array|string $allow

#### Return type

Thor\Http\Response\Response### function conflict()
409 CONFLICT

Used to signal to a client that the request generate conflict with the current state of the server.

#### Parameters

* string $payload

#### Return type

Thor\Http\Response\Response### function internalServerError()
500 INTERNAL SERVER ERROR

Indicates that the server encountered an unexpected condition.

#### Parameters

* string $payload = ""

#### Return type

Thor\Http\Response\Response### function notImplemented()
501 NOT IMPLEMENTED

Indicates that the server does not support the functionality to fulfill the request.

#### Return type

Thor\Http\Response\Response### function serviceUnavailable()
503 SERVICE UNAVAILABLE

Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

#### Parameters

* DateTimeInterface|int $retryAfter

#### Return type

Thor\Http\Response\Response
## Public methods

### function json()
Generates a custom JSON Response from specified data.

#### Parameters

* mixed $data
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

Thor\Http\Response\Response### function text()
Generates a custom plain text response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

Thor\Http\Response\Response### function html()
Generates a custom HTML response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

#### Return type

Thor\Http\Response\Response### function ok()
200 OK

OK response but respond with no content.

#### Parameters

* string $body = ""
* array $headers = []

#### Return type

Thor\Http\Response\Response### function created()
201 CREATED

OK response, a resource has been created and the response will point it.

#### Parameters

* string $location
* string $etag = ""
* ?DateTimeInterface $lastModified = (not string)

#### Return type

Thor\Http\Response\Response### function accepted()
202 ACCEPTED

OK response but still processing.

The payload MAY describe the request's status and point a status monitor.

#### Parameters

* string $payload = ""

#### Return type

Thor\Http\Response\Response### function noContent()
204 NO CONTENT

OK response but respond with no content.

#### Return type

Thor\Http\Response\Response### function resetContent()
205 RESET CONTENT

OK response with no content but tell the user agent to reload the resource.

#### Return type

Thor\Http\Response\Response### function moved()
301 MOVED PERMANENTLY

The resource has been moved permanently with no guaranty on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function found()
302 FOUND

Used for a temporary redirect with no guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function seeOther()
303 SEE OTHER

Used for redirection after a PUT or POST operation.

Always redirect to a GET request.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function notModified()
304 NOT MODIFIED

The resource has not changed.

Always redirect to a GET request.

#### Parameters

* ?Thor\Http\UriInterface $contentLocation = null
* string $eTag = ""
* DateTimeInterface $date = (not string)
* string $cacheControl = "no-cache"
* ?DateInterval $expires = null
* array|string $vary = "*"

#### Return type

Thor\Http\Response\Response### function temporaryRedirect()
307 TEMPORARY REDIRECT

Used for a temporary redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function permanentRedirect()
308 PERMANENT REDIRECT

Used for a permanent redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response### function badRequest()
400 BAD REQUEST

Signal to the client that the request contains some client's errors (syntax, message, etc.)

#### Parameters

* string $message = ""

#### Return type

Thor\Http\Response\Response### function unauthorized()
401 UNAUTHORIZED

"Unauthenticated". MUST provide a way to authenticate.

#### Parameters

* string $type
* ?string $realm = null
* bool $utf8 = true

#### Return type

Thor\Http\Response\Response### function forbidden()
403 FORBIDDEN

Signal to the client that the user has not the permission to access the resource.

#### Return type

Thor\Http\Response\Response### function notFound()
404 NOT FOUND

Signal to the client that the resource is not found at this Uri.

#### Parameters

* string $message = ""

#### Return type

Thor\Http\Response\Response### function methodNotAllowed()
405 METHOD NOT ALLOWED

Used to signal to a client that the request method is not valid for this resource.

#### Parameters

* array|string $allow

#### Return type

Thor\Http\Response\Response### function conflict()
409 CONFLICT

Used to signal to a client that the request generate conflict with the current state of the server.

#### Parameters

* string $payload

#### Return type

Thor\Http\Response\Response### function internalServerError()
500 INTERNAL SERVER ERROR

Indicates that the server encountered an unexpected condition.

#### Parameters

* string $payload = ""

#### Return type

Thor\Http\Response\Response### function notImplemented()
501 NOT IMPLEMENTED

Indicates that the server does not support the functionality to fulfill the request.

#### Return type

Thor\Http\Response\Response### function serviceUnavailable()
503 SERVICE UNAVAILABLE

Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

#### Parameters

* DateTimeInterface|int $retryAfter

#### Return type

Thor\Http\Response\Response
