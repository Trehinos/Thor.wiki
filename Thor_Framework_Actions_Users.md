# Users `final class`

**Namespace** : `Thor\Framework\Actions\Users`

User forms view and action and list WebController...
## Public methods

* [__construct](#__construct)()
* [usersInterface](#usersInterface)()
* [usersTable](#usersTable)()
* [usersTableActions](#usersTableActions)()
* [createForm](#createForm)()
* [createAction](#createAction)()
* [editForm](#editForm)()
* [editAction](#editAction)()
* [passwordForm](#passwordForm)()
* [passwordAction](#passwordAction)()
* [deleteAction](#deleteAction)()
* [userParametersFrom](#userParametersFrom)()
* [userParametersAction](#userParametersAction)()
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

### `__construct()`
#### Parameters

* `Thor\Web\WebServer $webServer`

<hr>

### `usersInterface()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `usersTable()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `usersTableActions()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `createForm()`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `createAction()`
#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `editForm()`
#### Parameters

* `string $public_id`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `editAction()`
#### Parameters

* `string $public_id`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `passwordForm()`
#### Parameters

* `string $public_id`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `passwordAction()`
#### Parameters

* `string $public_id`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `deleteAction()`
#### Parameters

* `string $public_id`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `userParametersFrom()`
#### Parameters

* `string $public_id`

#### Return type : `Thor\Http\Response\ResponseInterface`

<hr>

### `userParametersAction()`
#### Parameters

* `string $public_id`

#### Return type : `Thor\Http\Response\ResponseInterface`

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

