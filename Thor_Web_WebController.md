# WebController `abstract class`

> **FQN** : `Thor\Web\WebController`  
> **Extends** : [HttpController](Thor_Http_HttpController)  

  Base controller for web context.

## Summary

### Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [__construct](#__construct)()
* [hasMessages](#hasMessages)()
* [error](#error)()
* [getServer](#getServer)() :  Gets the server which has executed this Controller...
* [addMessage](#addMessage)()
* [getMessages](#getMessages)()
* [twigResponse](#twigResponse)() :  Returns a Response with twig rendering...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [WebServer](Thor_Web_WebServer) `$webServer`

<hr>

#### `hasMessages()`
##### Return type : `bool`

<hr>

#### `error()`
##### Parameters

* `string` `$languageKey`
* `string` `$hint = ""`

<hr>

#### `getServer()`
  Gets the server which has executed this Controller.

##### Return type : [WebServer](Thor_Web_WebServer)

<hr>

#### `addMessage()`
##### Parameters

* `string` `$message`
* `string` `$title = ""`
* `string` `$type = "info"`
* `string` `$muted = ""`

<hr>

#### `getMessages()`
##### Return type : `array`

<hr>

#### `twigResponse()`
  Returns a Response with twig rendering.

##### Parameters

* `string` `$fileName`
* `array` `$params = []`
* [HttpStatus](Thor_Http_Response_HttpStatus) `$status = (...)`
* `array` `$headers = []`
* `bool` `$retrieveMessages = false`

##### Return type : [Response](Thor_Http_Response_Response)

<hr>


