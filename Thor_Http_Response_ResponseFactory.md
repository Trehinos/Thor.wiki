# ResponseFactory `final class`

**Namesepace** : `Thor\Http\Response\ResponseFactory`

A factory to create standard Responses.

## Static methods

* [json](#json)() : Generates a custom JSON Response from specified data.

* [text](#text)() : Generates a custom plain text response.

* [html](#html)() : Generates a custom HTML response.

* [ok](#ok)() : 200 OK    
    
OK response but respond with no content.

* [created](#created)() : 201 CREATED    
    
OK response, a resource has been created and the response will point it.

* [accepted](#accepted)() : 202 ACCEPTED    
    
OK response but still processing.    
    
The payload MAY describe the request's status and point a status monitor.

* [noContent](#noContent)() : 204 NO CONTENT    
    
OK response but respond with no content.

* [resetContent](#resetContent)() : 205 RESET CONTENT    
    
OK response with no content but tell the user agent to reload the resource.

* [moved](#moved)() : 301 MOVED PERMANENTLY    
    
The resource has been moved permanently with no guaranty on the method and body idempotence.

* [found](#found)() : 302 FOUND    
    
Used for a temporary redirect with no guaranties on the method and body idempotence.

* [seeOther](#seeOther)() : 303 SEE OTHER    
    
Used for redirection after a PUT or POST operation.    
    
Always redirect to a GET request.

* [notModified](#notModified)() : 304 NOT MODIFIED    
    
The resource has not changed.    
    
Always redirect to a GET request.

* [temporaryRedirect](#temporaryRedirect)() : 307 TEMPORARY REDIRECT    
    
Used for a temporary redirect with guaranties on the method and body idempotence.

* [permanentRedirect](#permanentRedirect)() : 308 PERMANENT REDIRECT    
    
Used for a permanent redirect with guaranties on the method and body idempotence.

* [badRequest](#badRequest)() : 400 BAD REQUEST    
    
Signal to the client that the request contains some client's errors (syntax, message, etc.)

* [unauthorized](#unauthorized)() : 401 UNAUTHORIZED    
    
"Unauthenticated". MUST provide a way to authenticate.

* [forbidden](#forbidden)() : 403 FORBIDDEN    
    
Signal to the client that the user has not the permission to access the resource.

* [notFound](#notFound)() : 404 NOT FOUND    
    
Signal to the client that the resource is not found at this Uri.

* [methodNotAllowed](#methodNotAllowed)() : 405 METHOD NOT ALLOWED    
    
Used to signal to a client that the request method is not valid for this resource.

* [conflict](#conflict)() : 409 CONFLICT    
    
Used to signal to a client that the request generate conflict with the current state of the server.

* [internalServerError](#internalServerError)() : 500 INTERNAL SERVER ERROR    
    
Indicates that the server encountered an unexpected condition.

* [notImplemented](#notImplemented)() : 501 NOT IMPLEMENTED    
    
Indicates that the server does not support the functionality to fulfill the request.

* [serviceUnavailable](#serviceUnavailable)() : 503 SERVICE UNAVAILABLE    
    
Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.


## Public methods

* [json](#json)() : Generates a custom JSON Response from specified data.

* [text](#text)() : Generates a custom plain text response.

* [html](#html)() : Generates a custom HTML response.

* [ok](#ok)() : 200 OK    
    
OK response but respond with no content.

* [created](#created)() : 201 CREATED    
    
OK response, a resource has been created and the response will point it.

* [accepted](#accepted)() : 202 ACCEPTED    
    
OK response but still processing.    
    
The payload MAY describe the request's status and point a status monitor.

* [noContent](#noContent)() : 204 NO CONTENT    
    
OK response but respond with no content.

* [resetContent](#resetContent)() : 205 RESET CONTENT    
    
OK response with no content but tell the user agent to reload the resource.

* [moved](#moved)() : 301 MOVED PERMANENTLY    
    
The resource has been moved permanently with no guaranty on the method and body idempotence.

* [found](#found)() : 302 FOUND    
    
Used for a temporary redirect with no guaranties on the method and body idempotence.

* [seeOther](#seeOther)() : 303 SEE OTHER    
    
Used for redirection after a PUT or POST operation.    
    
Always redirect to a GET request.

* [notModified](#notModified)() : 304 NOT MODIFIED    
    
The resource has not changed.    
    
Always redirect to a GET request.

* [temporaryRedirect](#temporaryRedirect)() : 307 TEMPORARY REDIRECT    
    
Used for a temporary redirect with guaranties on the method and body idempotence.

* [permanentRedirect](#permanentRedirect)() : 308 PERMANENT REDIRECT    
    
Used for a permanent redirect with guaranties on the method and body idempotence.

* [badRequest](#badRequest)() : 400 BAD REQUEST    
    
Signal to the client that the request contains some client's errors (syntax, message, etc.)

* [unauthorized](#unauthorized)() : 401 UNAUTHORIZED    
    
"Unauthenticated". MUST provide a way to authenticate.

* [forbidden](#forbidden)() : 403 FORBIDDEN    
    
Signal to the client that the user has not the permission to access the resource.

* [notFound](#notFound)() : 404 NOT FOUND    
    
Signal to the client that the resource is not found at this Uri.

* [methodNotAllowed](#methodNotAllowed)() : 405 METHOD NOT ALLOWED    
    
Used to signal to a client that the request method is not valid for this resource.

* [conflict](#conflict)() : 409 CONFLICT    
    
Used to signal to a client that the request generate conflict with the current state of the server.

* [internalServerError](#internalServerError)() : 500 INTERNAL SERVER ERROR    
    
Indicates that the server encountered an unexpected condition.

* [notImplemented](#notImplemented)() : 501 NOT IMPLEMENTED    
    
Indicates that the server does not support the functionality to fulfill the request.

* [serviceUnavailable](#serviceUnavailable)() : 503 SERVICE UNAVAILABLE    
    
Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.


## Static methods

### json()
Generates a custom JSON Response from specified data.

#### Parameters

* mixed $data
* Thor\Http\Response\HttpStatus $status = (...)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (...)

#### Return type

Thor\Http\Response\Response

### text()
Generates a custom plain text response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (...)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (...)

#### Return type

Thor\Http\Response\Response

### html()
Generates a custom HTML response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (...)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (...)

#### Return type

Thor\Http\Response\Response

### ok()
200 OK    
    
OK response but respond with no content.

#### Parameters

* string $body = ""
* array $headers = []

#### Return type

Thor\Http\Response\Response

### created()
201 CREATED    
    
OK response, a resource has been created and the response will point it.

#### Parameters

* string $location
* string $etag = ""
* ?DateTimeInterface $lastModified = (...)

#### Return type

Thor\Http\Response\Response

### accepted()
202 ACCEPTED    
    
OK response but still processing.    
    
The payload MAY describe the request's status and point a status monitor.

#### Parameters

* string $payload = ""

#### Return type

Thor\Http\Response\Response

### noContent()
204 NO CONTENT    
    
OK response but respond with no content.

#### Return type

Thor\Http\Response\Response

### resetContent()
205 RESET CONTENT    
    
OK response with no content but tell the user agent to reload the resource.

#### Return type

Thor\Http\Response\Response

### moved()
301 MOVED PERMANENTLY    
    
The resource has been moved permanently with no guaranty on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### found()
302 FOUND    
    
Used for a temporary redirect with no guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### seeOther()
303 SEE OTHER    
    
Used for redirection after a PUT or POST operation.    
    
Always redirect to a GET request.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### notModified()
304 NOT MODIFIED    
    
The resource has not changed.    
    
Always redirect to a GET request.

#### Parameters

* ?Thor\Http\UriInterface $contentLocation = null
* string $eTag = ""
* DateTimeInterface $date = (...)
* string $cacheControl = "no-cache"
* ?DateInterval $expires = null
* array|string $vary = "*"

#### Return type

Thor\Http\Response\Response

### temporaryRedirect()
307 TEMPORARY REDIRECT    
    
Used for a temporary redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### permanentRedirect()
308 PERMANENT REDIRECT    
    
Used for a permanent redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### badRequest()
400 BAD REQUEST    
    
Signal to the client that the request contains some client's errors (syntax, message, etc.)

#### Parameters

* string $message = ""

#### Return type

Thor\Http\Response\Response

### unauthorized()
401 UNAUTHORIZED    
    
"Unauthenticated". MUST provide a way to authenticate.

#### Parameters

* string $type
* ?string $realm = null
* bool $utf8 = true

#### Return type

Thor\Http\Response\Response

### forbidden()
403 FORBIDDEN    
    
Signal to the client that the user has not the permission to access the resource.

#### Return type

Thor\Http\Response\Response

### notFound()
404 NOT FOUND    
    
Signal to the client that the resource is not found at this Uri.

#### Parameters

* string $message = ""

#### Return type

Thor\Http\Response\Response

### methodNotAllowed()
405 METHOD NOT ALLOWED    
    
Used to signal to a client that the request method is not valid for this resource.

#### Parameters

* array|string $allow

#### Return type

Thor\Http\Response\Response

### conflict()
409 CONFLICT    
    
Used to signal to a client that the request generate conflict with the current state of the server.

#### Parameters

* string $payload

#### Return type

Thor\Http\Response\Response

### internalServerError()
500 INTERNAL SERVER ERROR    
    
Indicates that the server encountered an unexpected condition.

#### Parameters

* string $payload = ""

#### Return type

Thor\Http\Response\Response

### notImplemented()
501 NOT IMPLEMENTED    
    
Indicates that the server does not support the functionality to fulfill the request.

#### Return type

Thor\Http\Response\Response

### serviceUnavailable()
503 SERVICE UNAVAILABLE    
    
Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

#### Parameters

* DateTimeInterface|int $retryAfter

#### Return type

Thor\Http\Response\Response


## Public methods

### json()
Generates a custom JSON Response from specified data.

#### Parameters

* mixed $data
* Thor\Http\Response\HttpStatus $status = (...)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (...)

#### Return type

Thor\Http\Response\Response

### text()
Generates a custom plain text response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (...)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (...)

#### Return type

Thor\Http\Response\Response

### html()
Generates a custom HTML response.

#### Parameters

* string $body
* Thor\Http\Response\HttpStatus $status = (...)
* array $headers = []
* Thor\Http\ProtocolVersion $version = (...)

#### Return type

Thor\Http\Response\Response

### ok()
200 OK    
    
OK response but respond with no content.

#### Parameters

* string $body = ""
* array $headers = []

#### Return type

Thor\Http\Response\Response

### created()
201 CREATED    
    
OK response, a resource has been created and the response will point it.

#### Parameters

* string $location
* string $etag = ""
* ?DateTimeInterface $lastModified = (...)

#### Return type

Thor\Http\Response\Response

### accepted()
202 ACCEPTED    
    
OK response but still processing.    
    
The payload MAY describe the request's status and point a status monitor.

#### Parameters

* string $payload = ""

#### Return type

Thor\Http\Response\Response

### noContent()
204 NO CONTENT    
    
OK response but respond with no content.

#### Return type

Thor\Http\Response\Response

### resetContent()
205 RESET CONTENT    
    
OK response with no content but tell the user agent to reload the resource.

#### Return type

Thor\Http\Response\Response

### moved()
301 MOVED PERMANENTLY    
    
The resource has been moved permanently with no guaranty on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### found()
302 FOUND    
    
Used for a temporary redirect with no guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### seeOther()
303 SEE OTHER    
    
Used for redirection after a PUT or POST operation.    
    
Always redirect to a GET request.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### notModified()
304 NOT MODIFIED    
    
The resource has not changed.    
    
Always redirect to a GET request.

#### Parameters

* ?Thor\Http\UriInterface $contentLocation = null
* string $eTag = ""
* DateTimeInterface $date = (...)
* string $cacheControl = "no-cache"
* ?DateInterval $expires = null
* array|string $vary = "*"

#### Return type

Thor\Http\Response\Response

### temporaryRedirect()
307 TEMPORARY REDIRECT    
    
Used for a temporary redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### permanentRedirect()
308 PERMANENT REDIRECT    
    
Used for a permanent redirect with guaranties on the method and body idempotence.

#### Parameters

* Thor\Http\UriInterface $uri

#### Return type

Thor\Http\Response\Response

### badRequest()
400 BAD REQUEST    
    
Signal to the client that the request contains some client's errors (syntax, message, etc.)

#### Parameters

* string $message = ""

#### Return type

Thor\Http\Response\Response

### unauthorized()
401 UNAUTHORIZED    
    
"Unauthenticated". MUST provide a way to authenticate.

#### Parameters

* string $type
* ?string $realm = null
* bool $utf8 = true

#### Return type

Thor\Http\Response\Response

### forbidden()
403 FORBIDDEN    
    
Signal to the client that the user has not the permission to access the resource.

#### Return type

Thor\Http\Response\Response

### notFound()
404 NOT FOUND    
    
Signal to the client that the resource is not found at this Uri.

#### Parameters

* string $message = ""

#### Return type

Thor\Http\Response\Response

### methodNotAllowed()
405 METHOD NOT ALLOWED    
    
Used to signal to a client that the request method is not valid for this resource.

#### Parameters

* array|string $allow

#### Return type

Thor\Http\Response\Response

### conflict()
409 CONFLICT    
    
Used to signal to a client that the request generate conflict with the current state of the server.

#### Parameters

* string $payload

#### Return type

Thor\Http\Response\Response

### internalServerError()
500 INTERNAL SERVER ERROR    
    
Indicates that the server encountered an unexpected condition.

#### Parameters

* string $payload = ""

#### Return type

Thor\Http\Response\Response

### notImplemented()
501 NOT IMPLEMENTED    
    
Indicates that the server does not support the functionality to fulfill the request.

#### Return type

Thor\Http\Response\Response

### serviceUnavailable()
503 SERVICE UNAVAILABLE    
    
Indicates that the server is not ready to respond. The response MUST contain a Retry-After field.

#### Parameters

* DateTimeInterface|int $retryAfter

#### Return type

Thor\Http\Response\Response


