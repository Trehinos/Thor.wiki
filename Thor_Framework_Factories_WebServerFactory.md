# WebServerFactory `final class`

**Namespace** : `Thor\Framework\Factories\WebServerFactory`

A factory to create the WebServer.

## Static methods

* [creatWebServerFromConfiguration](#creatWebServerFromConfiguration)()1
* [produce](#produce)()1

## Public methods

* [creatWebServerFromConfiguration](#creatWebServerFromConfiguration)()1
* [produce](#produce)()1

## Static methods

### `creatWebServerFromConfiguration()`
#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `Thor\Web\WebServer`

### `produce()`
#### Parameters

* `Thor\Http\Routing\Router $router`
* `?Thor\Security\SecurityInterface $security`
* `Thor\Database\PdoExtension\PdoCollection $pdoCollection`
* `Thor\Configuration\Configuration $language`
* `?Thor\Configuration\Configuration $twig_config = null`

#### Return type : `Thor\Web\WebServer`


## Public methods

### `creatWebServerFromConfiguration()`
#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `Thor\Web\WebServer`

### `produce()`
#### Parameters

* `Thor\Http\Routing\Router $router`
* `?Thor\Security\SecurityInterface $security`
* `Thor\Database\PdoExtension\PdoCollection $pdoCollection`
* `Thor\Configuration\Configuration $language`
* `?Thor\Configuration\Configuration $twig_config = null`

#### Return type : `Thor\Web\WebServer`


