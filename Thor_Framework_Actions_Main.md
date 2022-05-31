# Main `final class`

**Namespace** : `Thor\Framework\Actions\Main`

WebController, this is the main controller to serve Responses for the main routes of Thor.

## Public methods

* [index](#index)()1
* [indexPage](#indexPage)()1
* [help](#help)()1
* [documentationPage](#documentationPage)()1
* [menu](#menu)()1
* [changelog](#changelog)()1
* [about](#about)()1
* [legal](#legal)()1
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

### `index()`
#### Return type : `Thor\Http\Response\Response`

### `indexPage()`
#### Return type : `Thor\Http\Response\Response`

### `help()`
#### Return type : `Thor\Http\Response\Response`

### `documentationPage()`
#### Return type : `Thor\Http\Response\Response`

### `menu()`
#### Return type : `Thor\Http\Response\Response`

### `changelog()`
#### Return type : `Thor\Http\Response\Response`

### `about()`
#### Return type : `Thor\Http\Response\Response`

### `legal()`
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

