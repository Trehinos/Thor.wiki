# Main `final class`

> **Extends** : [WebController](Thor_Web_WebController)  
> **Namespace** : `Thor\Framework\Actions\Main`

WebController, this is the main controller to serve Responses for the main routes of Thor.

## Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

## Public methods

* [index](#index)()
* [indexPage](#indexPage)()
* [help](#help)()
* [documentationPage](#documentationPage)()
* [menu](#menu)()
* [changelog](#changelog)()
* [about](#about)()
* [legal](#legal)()

## Public methods

### `index()`
#### Attributes

* `#[Route('index', '/', HttpMethod "GET")]`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `indexPage()`
#### Attributes

* `#[Route('index-page', '/index', HttpMethod "GET")]`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `help()`
#### Attributes

* `#[Route('help', '/help', HttpMethod "GET")]`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `documentationPage()`
#### Attributes

* `#[Route('documentation', '/documentation', HttpMethod "GET")]`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `menu()`
#### Attributes

* `#[Route('menu')]`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `changelog()`
#### Attributes

* `#[Route('changelog', '/changelog', HttpMethod "GET")]`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `about()`
#### Attributes

* `#[Route('about', '/about', HttpMethod "GET")]`
#### Return type : `Thor\Http\Response\Response`

<hr>

### `legal()`
#### Attributes

* `#[Route('legal', '/legal', HttpMethod "GET")]`
#### Return type : `Thor\Http\Response\Response`

<hr>


