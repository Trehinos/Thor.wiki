# Thor\Http\Response\ResponseFactory  

A factory to create standard Responses.





## Methods

| Name | Description |
|------|-------------|
|[accepted](#responsefactoryaccepted)|202 ACCEPTED|
|[badRequest](#responsefactorybadrequest)|400 BAD REQUEST|
|[conflict](#responsefactoryconflict)|409 CONFLICT|
|[created](#responsefactorycreated)|201 CREATED|
|[forbidden](#responsefactoryforbidden)|403 FORBIDDEN|
|[found](#responsefactoryfound)|302 FOUND|
|[html](#responsefactoryhtml)|Generates a custom HTML response.|
|[internalServerError](#responsefactoryinternalservererror)|500 INTERNAL SERVER ERROR|
|[json](#responsefactoryjson)|Generates a custom JSON Response from specified data.|
|[methodNotAllowed](#responsefactorymethodnotallowed)|405 METHOD NOT ALLOWED|
|[moved](#responsefactorymoved)|301 MOVED PERMANENTLY|
|[noContent](#responsefactorynocontent)|204 NO CONTENT|
|[notFound](#responsefactorynotfound)|404 NOT FOUND|
|[notImplemented](#responsefactorynotimplemented)|501 NOT IMPLEMENTED|
|[notModified](#responsefactorynotmodified)|304 NOT MODIFIED|
|[ok](#responsefactoryok)|200 OK|
|[permanentRedirect](#responsefactorypermanentredirect)|308 PERMANENT REDIRECT|
|[resetContent](#responsefactoryresetcontent)|205 RESET CONTENT|
|[seeOther](#responsefactoryseeother)|303 SEE OTHER|
|[serviceUnavailable](#responsefactoryserviceunavailable)|503 SERVICE UNAVAILABLE|
|[temporaryRedirect](#responsefactorytemporaryredirect)|307 TEMPORARY REDIRECT|
|[text](#responsefactorytext)|Generates a custom plain text response.|
|[unauthorized](#responsefactoryunauthorized)|401 UNAUTHORIZED|




### ResponseFactory::accepted  

**Description**

```php
public static accepted (string $payload)
```

202 ACCEPTED 

OK response but still processing.  
  
The payload MAY describe the request's status and point a status monitor. 

**Parameters**

* `(string) $payload`

**Return Values**

`\Response`




<hr />


### ResponseFactory::badRequest  

**Description**

```php
public static badRequest (string $message)
```

400 BAD REQUEST 

Signal to the client that the request contains some client's errors (syntax, message, etc.) 

**Parameters**

* `(string) $message`

**Return Values**

`\Response`




<hr />


### ResponseFactory::conflict  

**Description**

```php
public static conflict (string $payload)
```

409 CONFLICT 

Used to signal to a client that the request generate conflict with the current state of the server. 

**Parameters**

* `(string) $payload`
: description on how to resolve the conflict.  

**Return Values**

`\Response`




<hr />


### ResponseFactory::created  

**Description**

```php
public static created (string $location, string $etag, \DateTimeInterface|null $lastModified)
```

201 CREATED 

OK response, a resource has been created and the response will point it. 

**Parameters**

* `(string) $location`
* `(string) $etag`
* `(\DateTimeInterface|null) $lastModified`

**Return Values**

`\Response`




<hr />


### ResponseFactory::forbidden  

**Description**

```php
public static forbidden (void)
```

403 FORBIDDEN 

Signal to the client that the user has not the permission to access the resource. 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Response`




<hr />


### ResponseFactory::found  

**Description**

```php
public static found (\UriInterface $uri)
```

302 FOUND 

Used for a temporary redirect with no guaranties on the method and body idempotence. 

**Parameters**

* `(\UriInterface) $uri`

**Return Values**

`\Response`




<hr />


### ResponseFactory::html  

**Description**

```php
public static html (string $body, \HttpStatus $status, array $headers, \ProtocolVersion $version)
```

Generates a custom HTML response. 

 

**Parameters**

* `(string) $body`
* `(\HttpStatus) $status`
* `(array) $headers`
* `(\ProtocolVersion) $version`

**Return Values**

`\Response`




<hr />


### ResponseFactory::internalServerError  

**Description**

```php
public static internalServerError (string $payload)
```

500 INTERNAL SERVER ERROR 

Indicates that the server encountered an unexpected condition. 

**Parameters**

* `(string) $payload`

**Return Values**

`\Response`




<hr />


### ResponseFactory::json  

**Description**

```php
public static json (mixed $data, \HttpStatus $status, array $headers, \ProtocolVersion $version)
```

Generates a custom JSON Response from specified data. 

 

**Parameters**

* `(mixed) $data`
* `(\HttpStatus) $status`
* `(array) $headers`
* `(\ProtocolVersion) $version`

**Return Values**

`\Response`




**Throws Exceptions**


`\JsonException`


<hr />


### ResponseFactory::methodNotAllowed  

**Description**

```php
public static methodNotAllowed (array|string $allow)
```

405 METHOD NOT ALLOWED 

Used to signal to a client that the request method is not valid for this resource. 

**Parameters**

* `(array|string) $allow`

**Return Values**

`\Response`




<hr />


### ResponseFactory::moved  

**Description**

```php
public static moved (\UriInterface $uri)
```

301 MOVED PERMANENTLY 

The resource has been moved permanently with no guaranty on the method and body idempotence. 

**Parameters**

* `(\UriInterface) $uri`

**Return Values**

`\Response`




<hr />


### ResponseFactory::noContent  

**Description**

```php
public static noContent (void)
```

204 NO CONTENT 

OK response but respond with no content. 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Response`




<hr />


### ResponseFactory::notFound  

**Description**

```php
public static notFound (string $message)
```

404 NOT FOUND 

Signal to the client that the resource is not found at this Uri. 

**Parameters**

* `(string) $message`

**Return Values**

`\Response`




<hr />


### ResponseFactory::notImplemented  

**Description**

```php
public static notImplemented (void)
```

501 NOT IMPLEMENTED 

Indicates that the server does not support the functionality to fulfill the request. 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Response`




<hr />


### ResponseFactory::notModified  

**Description**

```php
public static notModified (\UriInterface|null $contentLocation, string $eTag, \DateTimeInterface $date, string $cacheControl, \DateInterval|null $expires, array|string $vary)
```

304 NOT MODIFIED 

The resource has not changed.  
  
Always redirect to a GET request. 

**Parameters**

* `(\UriInterface|null) $contentLocation`
* `(string) $eTag`
* `(\DateTimeInterface) $date`
* `(string) $cacheControl`
* `(\DateInterval|null) $expires`
* `(array|string) $vary`

**Return Values**

`\Response`




<hr />


### ResponseFactory::ok  

**Description**

```php
public static ok (string $body, array $headers)
```

200 OK 

OK response but respond with no content. 

**Parameters**

* `(string) $body`
* `(array) $headers`

**Return Values**

`\Response`




<hr />


### ResponseFactory::permanentRedirect  

**Description**

```php
public static permanentRedirect (\UriInterface $uri)
```

308 PERMANENT REDIRECT 

Used for a permanent redirect with guaranties on the method and body idempotence. 

**Parameters**

* `(\UriInterface) $uri`

**Return Values**

`\Response`




<hr />


### ResponseFactory::resetContent  

**Description**

```php
public static resetContent (void)
```

205 RESET CONTENT 

OK response with no content but tell the user agent to reload the resource. 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Response`




<hr />


### ResponseFactory::seeOther  

**Description**

```php
public static seeOther (\UriInterface $uri)
```

303 SEE OTHER 

Used for redirection after a PUT or POST operation.  
  
Always redirect to a GET request. 

**Parameters**

* `(\UriInterface) $uri`

**Return Values**

`\Response`




<hr />


### ResponseFactory::serviceUnavailable  

**Description**

```php
public static serviceUnavailable (\DateTimeInterface|int $retryAfter)
```

503 SERVICE UNAVAILABLE 

Indicates that the server is not ready to respond. The response MUST contain a Retry-After field. 

**Parameters**

* `(\DateTimeInterface|int) $retryAfter`

**Return Values**

`\Response`




<hr />


### ResponseFactory::temporaryRedirect  

**Description**

```php
public static temporaryRedirect (\UriInterface $uri)
```

307 TEMPORARY REDIRECT 

Used for a temporary redirect with guaranties on the method and body idempotence. 

**Parameters**

* `(\UriInterface) $uri`

**Return Values**

`\Response`




<hr />


### ResponseFactory::text  

**Description**

```php
public static text (string $body, \HttpStatus $status, array $headers, \ProtocolVersion $version)
```

Generates a custom plain text response. 

 

**Parameters**

* `(string) $body`
* `(\HttpStatus) $status`
* `(array) $headers`
* `(\ProtocolVersion) $version`

**Return Values**

`\Response`




<hr />


### ResponseFactory::unauthorized  

**Description**

```php
public static unauthorized (string $type, ?string $realm, bool $utf8)
```

401 UNAUTHORIZED 

"Unauthenticated". MUST provide a way to authenticate. 

**Parameters**

* `(string) $type`
* `(?string) $realm`
: protected zone description.  
* `(bool) $utf8`

**Return Values**

`\Response`




<hr />

