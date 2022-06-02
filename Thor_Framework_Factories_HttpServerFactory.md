# HttpServerFactory `final class`

> **FQN** : `Thor\Framework\Factories\HttpServerFactory`  

  A factory to create HttpServers.

## Summary

### Static methods

* [createHttpServerFromConfiguration](#createHttpServerFromConfiguration)()
* [produceSecurity](#produceSecurity)()
* [produce](#produce)()

## Details

### Static methods

#### `createHttpServerFromConfiguration()`
##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

##### Return type : [HttpServer](Thor_Http_Server_HttpServer)

<hr>

#### `produceSecurity()`
##### Parameters

* [HttpServer](Thor_Http_Server_HttpServer) `$server`
* [SecurityConfiguration](Thor_Framework_Configurations_SecurityConfiguration) `$config`

##### Return type : [SecurityInterface](Thor_Security_SecurityInterface)

<hr>

#### `produce()`
##### Parameters

* [Router](Thor_Http_Routing_Router) `$router`
* [SecurityInterface](Thor_Security_SecurityInterface) `$security`
* [PdoCollection](Thor_Database_PdoExtension_PdoCollection) `$pdoCollection`
* [Configuration](Thor_Configuration_Configuration) `$language`

##### Return type : [HttpServer](Thor_Http_Server_HttpServer)

<hr>


