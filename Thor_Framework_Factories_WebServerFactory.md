# WebServerFactory `final class`

**Namesepace** : `Thor\Framework\Factories\WebServerFactory`

A factory to create the WebServer.

## Static methods

### function creatWebServerFromConfiguration()


#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

Thor\Web\WebServer### function produce()


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language
* ?Thor\Configuration\Configuration $twig_config = null

#### Return type

Thor\Web\WebServer
## Public methods

### function creatWebServerFromConfiguration()


#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

Thor\Web\WebServer### function produce()


#### Parameters

* Thor\Http\Routing\Router $router
* ?Thor\Security\SecurityInterface $security
* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* Thor\Configuration\Configuration $language
* ?Thor\Configuration\Configuration $twig_config = null

#### Return type

Thor\Web\WebServer
