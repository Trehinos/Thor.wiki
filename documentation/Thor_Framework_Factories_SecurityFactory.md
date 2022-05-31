# SecurityFactory `final class`

**Namesepace** : `Thor\Framework\Factories\SecurityFactory`

A factory to create the security context and firewalls from configuration.

## Static methods

### function produceSecurity : ?Thor\Security\SecurityInterface


#### Parameters

* Thor\Http\Server\HttpServer $server
* Thor\Framework\Configurations\SecurityConfiguration $config

### function produceFirewall : Thor\Security\Firewall


#### Parameters

* Thor\Security\SecurityInterface $security
* Thor\Http\Routing\Router $router
* Thor\Configuration\Configuration $firewallConfig


## Public methods

### function produceSecurity : ?Thor\Security\SecurityInterface


#### Parameters

* Thor\Http\Server\HttpServer $server
* Thor\Framework\Configurations\SecurityConfiguration $config

### function produceFirewall : Thor\Security\Firewall


#### Parameters

* Thor\Security\SecurityInterface $security
* Thor\Http\Routing\Router $router
* Thor\Configuration\Configuration $firewallConfig


