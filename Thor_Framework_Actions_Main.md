# Main `final class`

> **FQN** : `Thor\Framework\Actions\Main`  
> **Extends** : [WebController](Thor_Web_WebController)  

  WebController, this is the main controller to serve Responses for the main routes of Thor.

## Summary

### Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [index](#index)()
* [indexPage](#indexPage)()
* [help](#help)()
* [documentationPage](#documentationPage)()
* [menu](#menu)()
* [changelog](#changelog)()
* [about](#about)()
* [legal](#legal)()

## Details

### Public methods

#### `index()`
##### Attributes

* `#[Route('index', '/', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `indexPage()`
##### Attributes

* `#[Route('index-page', '/index', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `help()`
##### Attributes

* `#[Route('help', '/help', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `documentationPage()`
##### Attributes

* `#[Route('documentation', '/documentation', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `menu()`
##### Attributes

* `#[Route('menu')]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `changelog()`
##### Attributes

* `#[Route('changelog', '/changelog', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `about()`
##### Attributes

* `#[Route('about', '/about', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `legal()`
##### Attributes

* `#[Route('legal', '/legal', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>


