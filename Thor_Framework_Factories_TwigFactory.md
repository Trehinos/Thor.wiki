# TwigFactory `final class`

> **Namespace** : `Thor\Framework\Factories\TwigFactory`

A factory to create the Twig Environment from configuration.

## Static methods

* [createTwigFromConfiguration](#createTwigFromConfiguration)()

## Public methods

* [__construct](#__construct)()
* [produce](#produce)()
* [addDefaults](#addDefaults)()

## Static methods

### `createTwigFromConfiguration()`
#### Parameters

* Thor\Web\WebServer `$server`
* Thor\Configuration\Configuration `$twig_config`

#### Return type : `Twig\Environment`

<hr>


## Public methods

### `__construct()`
#### Parameters

* Thor\Configuration\Configuration `$twigConfig`

<hr>

### `produce()`
#### Return type : `Twig\Environment`

<hr>

### `addDefaults()`
#### Parameters

* Thor\Web\WebServer `$server`
* Thor\Http\Routing\Router `$router`

#### Return type : `self`

<hr>


