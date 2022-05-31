# TwigFactory `final class`

**Namesepace** : `Thor\Framework\Factories\TwigFactory`

A factory to create the Twig Environment from configuration.

## Static methods

### function defaultTwigEnvironment : Twig\Environment


#### Parameters

* Thor\Configuration\Configuration $twig_config

### function createTwigFromConfiguration : Twig\Environment


#### Parameters

* Thor\Web\WebServer $server
* Thor\Configuration\Configuration $twig_config


## Public methods

### function __construct : 


#### Parameters

* Thor\Configuration\Configuration $twigConfig

### function createTwigFromConfiguration : Twig\Environment


#### Parameters

* Thor\Web\WebServer $server
* Thor\Configuration\Configuration $twig_config

### function produce : Twig\Environment


### function addDefaults : self


#### Parameters

* Thor\Web\WebServer $server
* Thor\Http\Routing\Router $router


