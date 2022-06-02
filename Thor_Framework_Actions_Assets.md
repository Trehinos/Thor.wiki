# Assets `final class`

> **FQN** : `Thor\Framework\Actions\Assets`  
> **Extends** : [WebController](Thor_Web_WebController)  

## Summary

### Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [__construct](#__construct)()
* [asset](#asset)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* [WebServer](Thor_Web_WebServer) `$webServer`

<hr>

#### `asset()`
##### Parameters

* `string` `$identifier`

##### Attributes

* `#[Route('load-asset', '/asset/$asset', {"asset":".+"})]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>


