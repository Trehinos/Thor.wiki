# Security `final class`

> **Extends** : [WebController](Thor_Web_WebController)  
> **Namespace** : `Thor\Framework\Actions\Security`

WebController of security routes (login, check and logout).

## Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

## Public methods

* [login](#login)()
* [check](#check)()
* [logout](#logout)()

## Public methods

### `login()`
#### Attributes

* `#[Route('login', '/login', HttpMethod "GET")]`
#### Return type : `[ResponseInterface](Thor_Http_Response_ResponseInterface)`

<hr>

### `check()`
#### Attributes

* `#[Route('check', '/check', HttpMethod "POST")]`
#### Return type : `[ResponseInterface](Thor_Http_Response_ResponseInterface)`

<hr>

### `logout()`
#### Attributes

* `#[Route('logout', '/logout', HttpMethod "GET")]`
#### Return type : `[ResponseInterface](Thor_Http_Response_ResponseInterface)`

<hr>


