# WebServerFactory `final class`

**Namespace** : `Thor\Framework\Factories\WebServerFactory`

A factory to create the WebServer...
## Static methods

* [creatWebServerFromConfiguration](#creatWebServerFromConfiguration)()
* [produce](#produce)()

## Public methods

* [creatWebServerFromConfiguration](#creatWebServerFromConfiguration)()
* [produce](#produce)()

## Static methods

### `creatWebServerFromConfiguration()`
#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `Thor\Web\WebServer`

<hr>

### `produce()`
#### Parameters

* `Thor\Http\Routing\Router $router`
* `?Thor\Security\SecurityInterface $security`
* `Thor\Database\PdoExtension\PdoCollection $pdoCollection`
* `Thor\Configuration\Configuration $language`
* `?Thor\Configuration\Configuration $twig_config = null`

#### Return type : `Thor\Web\WebServer`

<hr>


## Public methods

### `creatWebServerFromConfiguration()`
#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `Thor\Web\WebServer`

<hr>

### `produce()`
#### Parameters

* `Thor\Http\Routing\Router $router`
* `?Thor\Security\SecurityInterface $security`
* `Thor\Database\PdoExtension\PdoCollection $pdoCollection`
* `Thor\Configuration\Configuration $language`
* `?Thor\Configuration\Configuration $twig_config = null`

#### Return type : `Thor\Web\WebServer`

<hr>


