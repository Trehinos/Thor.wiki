# Main `final class`

**Namespace** : `Thor\Framework\Actions\Main`

WebController, this is the main controller to serve Responses for the main ...
## Public methods

* [index](#index)()
* [indexPage](#indexPage)()
* [help](#help)()
* [documentationPage](#documentationPage)()
* [menu](#menu)()
* [changelog](#changelog)()
* [about](#about)()
* [legal](#legal)()
* [__construct](#__construct)()
* [hasMessages](#hasMessages)()
* [error](#error)()
* [getServer](#getServer)()
* [addMessage](#addMessage)()
* [getMessages](#getMessages)()
* [twigResponse](#twigResponse)() : Returns a Response with twig rendering...
* [getRequest](#getRequest)() : Gets the request send by the client...
* [attribute](#attribute)() : Gets an attribute from the request...
* [get](#get)() : Gets a query parameter from the request...
* [post](#post)() : Gets a POST parameter from the request...
* [server](#server)() : Gets a SERVER attribute from the request...
* [cookie](#cookie)() : Gets a cookie value...
* [header](#header)() : Gets a header from the request...
* [file](#file)() : Gets an uploaded file from the request...
* [redirect](#redirect)() : Sends a redirect response with an Uri corresponding the route name...

## Public methods

### `index()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `indexPage()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `help()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `documentationPage()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `menu()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `changelog()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `about()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `legal()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `__construct()`
#### Parameters

* `Thor\Web\WebServer $webServer`

<hr>

### `hasMessages()`
#### Return type : `bool`

<hr>

### `error()`
#### Parameters

* `string $languageKey`
* `string $hint = ""`

<hr>

### `getServer()`
#### Return type : `Thor\Web\WebServer`

<hr>

### `addMessage()`
#### Parameters

* `string $message`
* `string $title = ""`
* `string $type = "info"`
* `string $muted = ""`

<hr>

### `getMessages()`
#### Return type : `array`

<hr>

### `twigResponse()`
Returns a Response with twig rendering.

#### Parameters

* `string $fileName`
* `array $params = []`
* `Thor\Http\Response\HttpStatus $status = (...)`
* `array $headers = []`
* `bool $retrieveMessages = false`

#### Return type : `Thor\Http\Response\Response`

<hr>

### `getRequest()`
Gets the request send by the client.

#### Return type : `Thor\Http\Request\ServerRequestInterface`

<hr>

### `attribute()`
Gets an attribute from the request.

#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`

<hr>

### `get()`
Gets a query parameter from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

<hr>

### `post()`
Gets a POST parameter from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

<hr>

### `server()`
Gets a SERVER attribute from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

<hr>

### `cookie()`
Gets a cookie value.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

<hr>

### `header()`
Gets a header from the request.

#### Parameters

* `string $name`
* `array|string|null $default = null`

#### Return type : `array|string|null`

<hr>

### `file()`
Gets an uploaded file from the request.

#### Parameters

* `string $name`

#### Return type : `?Thor\Http\Request\UploadedFileInterface`

<hr>

### `redirect()`
Sends a redirect response with an Uri corresponding the route name.

#### Parameters

* `string $routeName`
* `array $params = []`
* `array $query = []`
* `Thor\Http\Response\HttpStatus $status = (...)`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>


## Public properties

### `method:Thor\Http\Request\HttpMethod`
### `uri:Thor\Http\UriInterface`

