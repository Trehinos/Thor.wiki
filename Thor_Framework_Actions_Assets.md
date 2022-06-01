# Assets `final class`

> **Extends** : [WebController](Thor_Web_WebController)  
> **Namespace** : `Thor\Framework\Actions\Assets`

## Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

## Public methods

* [__construct](#__construct)()
* [asset](#asset)()

## Public methods

### `__construct()`
#### Parameters

* [WebServer](Thor_Web_WebServer) `$webServer`

<hr>

### `asset()`
#### Parameters

* string `$identifier`

#### Attributes

* `#[Route('load-asset', '/asset/$asset', {"asset":".+"})]`
#### Return type : `[Response](Thor_Http_Response_Response)`

<hr>


