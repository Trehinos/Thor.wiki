# Configuration `final class`

**Namespace** : `Thor\Framework\Actions\Configuration`

## Public methods

* [configView](#configView)()1
* [saveConfig](#saveConfig)()1
* [databaseView](#databaseView)()1
* [saveDatabase](#saveDatabase)()1
* [securityView](#securityView)()1
* [saveSecurity](#saveSecurity)()1
* [notImplemented](#notImplemented)()1
* [__construct](#__construct)()1
* [hasMessages](#hasMessages)()1
* [error](#error)()1
* [getServer](#getServer)()1
* [addMessage](#addMessage)()1
* [getMessages](#getMessages)()1
* [twigResponse](#twigResponse)() : Returns a Response with twig rendering.
* [getRequest](#getRequest)() : Gets the request send by the client.
* [attribute](#attribute)() : Gets an attribute from the request.
* [get](#get)() : Gets a query parameter from the request.
* [post](#post)() : Gets a POST parameter from the request.
* [server](#server)() : Gets a SERVER attribute from the request.
* [cookie](#cookie)() : Gets a cookie value.
* [header](#header)() : Gets a header from the request.
* [file](#file)() : Gets an uploaded file from the request.
* [redirect](#redirect)() : Sends a redirect response with an Uri corresponding the route name.

## Public methods

### `configView()`
#### Return type : `Thor\Http\Response\Response`

### `saveConfig()`
#### Return type : `Thor\Http\Response\Response`

### `databaseView()`
#### Return type : `Thor\Http\Response\Response`

### `saveDatabase()`
#### Return type : `Thor\Http\Response\Response`

### `securityView()`
#### Return type : `Thor\Http\Response\Response`

### `saveSecurity()`
#### Return type : `Thor\Http\Response\Response`

### `notImplemented()`
#### Return type : `Thor\Http\Response\Response`

### `__construct()`
#### Parameters

* `Thor\Web\WebServer $webServer`

#### Return type : ``

### `hasMessages()`
#### Return type : `bool`

### `error()`
#### Parameters

* `string $languageKey`
* `string $hint = ""`

#### Return type : `void`

### `getServer()`
#### Return type : `Thor\Web\WebServer`

### `addMessage()`
#### Parameters

* `string $message`
* `string $title = ""`
* `string $type = "info"`
* `string $muted = ""`

#### Return type : `void`

### `getMessages()`
#### Return type : `array`

### `twigResponse()`
Returns a Response with twig rendering.

#### Parameters

* `string $fileName`
* `array $params = []`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `bool $retrieveMessages = false`

#### Return type : `Thor\Http\Response\Response`

### `getRequest()`
Gets the request send by the client.

#### Return type : `Thor\Http\Request\ServerRequestInterface`

### `attribute()`
Gets an attribute from the request.

#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`

### `get()`
Gets a query parameter from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `post()`
Gets a POST parameter from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `server()`
Gets a SERVER attribute from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `cookie()`
Gets a cookie value.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `header()`
Gets a header from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

### `file()`
Gets an uploaded file from the request.

#### Parameters

* `string $name`

#### Return type : `?Thor\Http\Request\UploadedFileInterface`

### `redirect()`
Sends a redirect response with an Uri corresponding the route name.

#### Parameters

* `string $routeName`
* `array $params = []`
* `array $query = []`
* `Thor\Http\Response\HttpStatus $status = (...)`

#### Return type : `Thor\Http\Response\ResponseInterface`


## Public properties

### `method:Thor\Http\Request\HttpMethod`
### `uri:Thor\Http\UriInterface`

