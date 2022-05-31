# TwigFactory `final class`

**Namespace** : `Thor\Framework\Factories\TwigFactory`

A factory to create the Twig Environment from configuration.

## Static methods

* [defaultTwigEnvironment](#defaultTwigEnvironment)()1
* [createTwigFromConfiguration](#createTwigFromConfiguration)()1

## Public methods

* [__construct](#__construct)()1
* [createTwigFromConfiguration](#createTwigFromConfiguration)()1
* [produce](#produce)()1
* [addDefaults](#addDefaults)()1

## Static methods

### `defaultTwigEnvironment()`
#### Parameters

* `Thor\Configuration\Configuration $twig_config`

#### Return type : `Twig\Environment`

### `createTwigFromConfiguration()`
#### Parameters

* `Thor\Web\WebServer $server`
* `Thor\Configuration\Configuration $twig_config`

#### Return type : `Twig\Environment`


## Public methods

### `__construct()`
#### Parameters

* `Thor\Configuration\Configuration $twigConfig`

#### Return type : ``

### `createTwigFromConfiguration()`
#### Parameters

* `Thor\Web\WebServer $server`
* `Thor\Configuration\Configuration $twig_config`

#### Return type : `Twig\Environment`

### `produce()`
#### Return type : `Twig\Environment`

### `addDefaults()`
#### Parameters

* `Thor\Web\WebServer $server`
* `Thor\Http\Routing\Router $router`

#### Return type : `self`


