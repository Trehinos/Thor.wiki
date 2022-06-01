# TwigFunctionFactory `final class`

> **Namespace** : `Thor\Framework\Factories\TwigFunctionFactory`

A factory to create twig Functions.

## Static methods

* [toast](#toast)()
* [asset](#asset)()
* [option](#option)()
* [authorized](#authorized)()
* [url](#url)()
* [icon](#icon)()
* [render](#render)()
* [dump](#dump)()
* [uuid](#uuid)()

## Static methods

### `toast()`
#### Return type : `Twig\TwigFunction`

<hr>

### `asset()`
#### Parameters

* array `$assetsList`

#### Return type : `Twig\TwigFunction`

<hr>

### `option()`
#### Return type : `Twig\TwigFunction`

<hr>

### `authorized()`
#### Parameters

* [SecurityInterface](?Thor_Security_SecurityInterface) `$security = null`

#### Return type : `Twig\TwigFunction`

<hr>

### `url()`
#### Parameters

* [Router](Thor_Http_Routing_Router) `$router`

#### Return type : `Twig\TwigFunction`

<hr>

### `icon()`
#### Return type : `Twig\TwigFunction`

<hr>

### `render()`
#### Parameters

* [WebServer](Thor_Web_WebServer) `$server`

#### Return type : `Twig\TwigFunction`

<hr>

### `dump()`
#### Return type : `Twig\TwigFunction`

<hr>

### `uuid()`
#### Parameters

* int `$defaultSize = 8`

#### Return type : `Twig\TwigFunction`

<hr>


