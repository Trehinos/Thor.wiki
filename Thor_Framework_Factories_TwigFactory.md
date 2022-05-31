# TwigFactory `final class`

**Namesepace** : `Thor\Framework\Factories\TwigFactory`

A factory to create the Twig Environment from configuration.

## Static methods

### function defaultTwigEnvironment()


#### Parameters

* Thor\Configuration\Configuration $twig_config

#### Return type

Twig\Environment### function createTwigFromConfiguration()


#### Parameters

* Thor\Web\WebServer $server
* Thor\Configuration\Configuration $twig_config

#### Return type

Twig\Environment
## Public methods

### function __construct()


#### Parameters

* Thor\Configuration\Configuration $twigConfig

#### Return type

### function createTwigFromConfiguration()


#### Parameters

* Thor\Web\WebServer $server
* Thor\Configuration\Configuration $twig_config

#### Return type

Twig\Environment### function produce()


#### Return type

Twig\Environment### function addDefaults()


#### Parameters

* Thor\Web\WebServer $server
* Thor\Http\Routing\Router $router

#### Return type

self
