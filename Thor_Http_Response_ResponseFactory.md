# ResponseFactory `final class`

**Namesepace** : `Thor\Http\Response\ResponseFactory`

A factory to create standard Responses.

## Static methods

### function json : Thor\Http\Response\Response
Generates a custom JSON Response from specified data.

#### Parameters

* mixed $data
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function text : Thor\Http\Response\Response
Generates a custom plain text response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function html : Thor\Http\Response\Response
Generates a custom HTML response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function ok : Thor\Http\Response\Response
200 OK

OK response but respond with no content.

#### Parameters

* string $body = ""
* array $headers = []

### function created : Thor\Http\Response\Response
201 CREATED

OK response, a resource has been created and the response will point it.

#### Parameters

* string $location
* string $etag = ""
* ?DateTimeInterface $lastModified = (not string)

### function accepted : Thor\Http\Response\Response
202 ACCEPTED

OK response but still processing.

The payload MAY describe the request's status and point a status monitor.

#### Parameters

* string $payload = ""

### function noContent : Thor\Http\Response\Response
204 NO CONTENT

OK response but respond with no content.

### function resetContent : Thor\Http\Response\Response
205 RESET CONTENT

OK response with no content but tell the user agent to reload the resource.

### function moved : Thor\Http\Response\Response
301 MOVED PERMANENTLY

The resource has been moved permanently with no guaranty on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

### function found : Thor\Http\Response\Response
302 FOUND

Used for a temporary redirect with no guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

### function seeOther : Thor\Http\Response\Response
303 SEE OTHER

Used for redirection after a PUT or POST operation.

Always redirect to a GET request.

#### Parameters

* Thor\Http\UriInterface $uri

### function notModified : Thor\Http\Response\Response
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

### function temporaryRedirect : Thor\Http\Response\Response
307 TEMPORARY REDIRECT

Used for a temporary redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

### function permanentRedirect : Thor\Http\Response\Response
308 PERMANENT REDIRECT

Used for a permanent redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

### function badRequest : Thor\Http\Response\Response
400 BAD REQUEST

Signal to the client that the request contains some client's errors (syntax, message, etc.)

#### Parameters

* string $message = ""

### function unauthorized : Thor\Http\Response\Response
401 UNAUTHORIZED

"Unauthenticated". MUST provide a way to authenticate.

#### Parameters

* string $type
* ?string $realm = null
* bool $utf8 = true

### function forbidden : Thor\Http\Response\Response
403 FORBIDDEN

Signal to the client that the user has not the permission to access the resource.

### function notFound : Thor\Http\Response\Response
404 NOT FOUND

Signal to the client that the resource is not found at this Uri.

#### Parameters

* string $message = ""

### function methodNotAllowed : Thor\Http\Response\Response
405 METHOD NOT ALLOWED

Used to signal to a client that the request method is not valid for this resource.

#### Parameters

* array|string $allow

### function conflict : Thor\Http\Response\Response
409 CONFLICT

Used to signal to a client that the request generate conflict with the current state of the server.

#### Parameters

* string $payload

### function internalServerError : Thor\Http\Response\Response
500 INTERNAL SERVER ERROR

Indicates that the server encountered an unexpected condition.

#### Parameters

* string $payload = ""

### function notImplemented : Thor\Http\Response\Response
501 NOT IMPLEMENTED

Indicates that the server does not support the functionality to fulfill the request.

### function serviceUnavailable : Thor\Http\Response\Response
503 SERVICE UNAVAILABLE

Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

#### Parameters

* DateTimeInterface|int $retryAfter


## Public methods

### function json : Thor\Http\Response\Response
Generates a custom JSON Response from specified data.

#### Parameters

* mixed $data
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function text : Thor\Http\Response\Response
Generates a custom plain text response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function html : Thor\Http\Response\Response
Generates a custom HTML response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (not string)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (not string)

### function ok : Thor\Http\Response\Response
200 OK

OK response but respond with no content.

#### Parameters

* string $body = ""
* array $headers = []

### function created : Thor\Http\Response\Response
201 CREATED

OK response, a resource has been created and the response will point it.

#### Parameters

* string $location
* string $etag = ""
* ?DateTimeInterface $lastModified = (not string)

### function accepted : Thor\Http\Response\Response
202 ACCEPTED

OK response but still processing.

The payload MAY describe the request's status and point a status monitor.

#### Parameters

* string $payload = ""

### function noContent : Thor\Http\Response\Response
204 NO CONTENT

OK response but respond with no content.

### function resetContent : Thor\Http\Response\Response
205 RESET CONTENT

OK response with no content but tell the user agent to reload the resource.

### function moved : Thor\Http\Response\Response
301 MOVED PERMANENTLY

The resource has been moved permanently with no guaranty on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

### function found : Thor\Http\Response\Response
302 FOUND

Used for a temporary redirect with no guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

### function seeOther : Thor\Http\Response\Response
303 SEE OTHER

Used for redirection after a PUT or POST operation.

Always redirect to a GET request.

#### Parameters

* Thor\Http\UriInterface $uri

### function notModified : Thor\Http\Response\Response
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

### function temporaryRedirect : Thor\Http\Response\Response
307 TEMPORARY REDIRECT

Used for a temporary redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

### function permanentRedirect : Thor\Http\Response\Response
308 PERMANENT REDIRECT

Used for a permanent redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

### function badRequest : Thor\Http\Response\Response
400 BAD REQUEST

Signal to the client that the request contains some client's errors (syntax, message, etc.)

#### Parameters

* string $message = ""

### function unauthorized : Thor\Http\Response\Response
401 UNAUTHORIZED

"Unauthenticated". MUST provide a way to authenticate.

#### Parameters

* string $type
* ?string $realm = null
* bool $utf8 = true

### function forbidden : Thor\Http\Response\Response
403 FORBIDDEN

Signal to the client that the user has not the permission to access the resource.

### function notFound : Thor\Http\Response\Response
404 NOT FOUND

Signal to the client that the resource is not found at this Uri.

#### Parameters

* string $message = ""

### function methodNotAllowed : Thor\Http\Response\Response
405 METHOD NOT ALLOWED

Used to signal to a client that the request method is not valid for this resource.

#### Parameters

* array|string $allow

### function conflict : Thor\Http\Response\Response
409 CONFLICT

Used to signal to a client that the request generate conflict with the current state of the server.

#### Parameters

* string $payload

### function internalServerError : Thor\Http\Response\Response
500 INTERNAL SERVER ERROR

Indicates that the server encountered an unexpected condition.

#### Parameters

* string $payload = ""

### function notImplemented : Thor\Http\Response\Response
501 NOT IMPLEMENTED

Indicates that the server does not support the functionality to fulfill the request.

### function serviceUnavailable : Thor\Http\Response\Response
503 SERVICE UNAVAILABLE

Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

#### Parameters

* DateTimeInterface|int $retryAfter


