# TwigFactory `final class`

**Namesepace** : `Thor\Framework\Factories\TwigFactory`

A factory to create the Twig Environment from configuration.

## Static methods

* [defaultTwigEnvironment](#defaultTwigEnvironment)() : 

* [createTwigFromConfiguration](#createTwigFromConfiguration)() : 


## Public methods

* [__construct](#__construct)() : 

* [createTwigFromConfiguration](#createTwigFromConfiguration)() : 

* [produce](#produce)() : 

* [addDefaults](#addDefaults)() : 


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


