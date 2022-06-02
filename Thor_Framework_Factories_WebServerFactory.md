# WebServerFactory `final class`

> **FQN** : `Thor\Framework\Factories\WebServerFactory`  

  A factory to create the WebServer.

## Summary

### Static methods

* [creatWebServerFromConfiguration](#creatWebServerFromConfiguration)()
* [produce](#produce)()

## Details

### Static methods

#### `creatWebServerFromConfiguration()`
##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

##### Return type : [WebServer](Thor_Web_WebServer)

<hr>

#### `produce()`
##### Parameters

* [Router](Thor_Http_Routing_Router) `$router`
* [SecurityInterface](Thor_Security_SecurityInterface) `$security`
* [PdoCollection](Thor_Database_PdoExtension_PdoCollection) `$pdoCollection`
* [Configuration](Thor_Configuration_Configuration) `$language`
* [Configuration](Thor_Configuration_Configuration) `$twig_config = null`

##### Return type : [WebServer](Thor_Web_WebServer)

<hr>


