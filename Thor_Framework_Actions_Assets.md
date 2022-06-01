# Assets `final class`

> **Extends** : [WebController](Thor\Web\WebController)  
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

* `Thor\Web\WebServer $webServer`

<hr>

### `asset()`
#### Parameters

* `string $identifier`

#### Attributes

* `#[Route('load-asset', '/asset/$asset', {"asset":".+"})]`
#### Return type : `Thor\Http\Response\Response`

<hr>


