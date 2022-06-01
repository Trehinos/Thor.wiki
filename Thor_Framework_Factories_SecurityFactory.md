# SecurityFactory `final class`

> **Namespace** : `Thor\Framework\Factories\SecurityFactory`

A factory to create the security context and firewalls from configuration.

## Static methods

* [produceSecurity](#produceSecurity)()
* [produceFirewall](#produceFirewall)()

## Static methods

### `produceSecurity()`
#### Parameters

* [HttpServer](Thor_Http_Server_HttpServer) `$server`
* [SecurityConfiguration](Thor_Framework_Configurations_SecurityConfiguration) `$config`

#### Return type : `[SecurityInterface](?Thor_Security_SecurityInterface)`

<hr>

### `produceFirewall()`
#### Parameters

* [SecurityInterface](Thor_Security_SecurityInterface) `$security`
* [Router](Thor_Http_Routing_Router) `$router`
* [Configuration](Thor_Configuration_Configuration) `$firewallConfig`

#### Return type : `[Firewall](Thor_Security_Firewall)`

<hr>


