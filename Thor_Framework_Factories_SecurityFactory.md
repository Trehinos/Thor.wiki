# SecurityFactory `final class`

**Namespace** : `Thor\Framework\Factories\SecurityFactory`

A factory to create the security context and firewalls from configuration...
## Static methods

* [produceSecurity](#produceSecurity)()
* [produceFirewall](#produceFirewall)()

## Public methods

* [produceSecurity](#produceSecurity)()
* [produceFirewall](#produceFirewall)()

## Static methods

### `produceSecurity()`
#### Parameters

* `Thor\Http\Server\HttpServer $server`
* `Thor\Framework\Configurations\SecurityConfiguration $config`

#### Return type : `?Thor\Security\SecurityInterface`

<hr>

### `produceFirewall()`
#### Parameters

* `Thor\Security\SecurityInterface $security`
* `Thor\Http\Routing\Router $router`
* `Thor\Configuration\Configuration $firewallConfig`

#### Return type : `Thor\Security\Firewall`

<hr>


## Public methods

### `produceSecurity()`
#### Parameters

* `Thor\Http\Server\HttpServer $server`
* `Thor\Framework\Configurations\SecurityConfiguration $config`

#### Return type : `?Thor\Security\SecurityInterface`

<hr>

### `produceFirewall()`
#### Parameters

* `Thor\Security\SecurityInterface $security`
* `Thor\Http\Routing\Router $router`
* `Thor\Configuration\Configuration $firewallConfig`

#### Return type : `Thor\Security\Firewall`

<hr>


