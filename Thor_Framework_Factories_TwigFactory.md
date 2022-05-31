# TwigFactory `final class`

**Namespace** : `Thor\Framework\Factories\TwigFactory`

A factory to create the Twig Environment from configuration...
## Static methods

* [defaultTwigEnvironment](#defaultTwigEnvironment)()
* [createTwigFromConfiguration](#createTwigFromConfiguration)()

## Public methods

* [__construct](#__construct)()
* [createTwigFromConfiguration](#createTwigFromConfiguration)()
* [produce](#produce)()
* [addDefaults](#addDefaults)()

## Static methods

### `defaultTwigEnvironment()`
#### Parameters

* `Thor\Configuration\Configuration $twig_config`

#### Return type : `Twig\Environment`

<hr>

### `createTwigFromConfiguration()`
#### Parameters

* `Thor\Web\WebServer $server`
* `Thor\Configuration\Configuration $twig_config`

#### Return type : `Twig\Environment`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `Thor\Configuration\Configuration $twigConfig`

<hr>

### `createTwigFromConfiguration()`
#### Parameters

* `Thor\Web\WebServer $server`
* `Thor\Configuration\Configuration $twig_config`

#### Return type : `Twig\Environment`

<hr>

### `produce()`
#### Return type : `Twig\Environment`

<hr>

### `addDefaults()`
#### Parameters

* `Thor\Web\WebServer $server`
* `Thor\Http\Routing\Router $router`

#### Return type : `self`

<hr>


