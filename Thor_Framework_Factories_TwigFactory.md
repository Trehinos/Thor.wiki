# TwigFactory `final class`

> **FQN** : `Thor\Framework\Factories\TwigFactory`  

  A factory to create the Twig Environment from configuration.

## Summary

### Static methods

* [createTwigFromConfiguration](#createTwigFromConfiguration)()

### Public methods

* [__construct](#__construct)()
* [produce](#produce)()
* [addDefaults](#addDefaults)()

## Details

### Static methods

#### `createTwigFromConfiguration()`
##### Parameters

* [WebServer](Thor_Web_WebServer) `$server`
* [Configuration](Thor_Configuration_Configuration) `$twig_config`

##### Return type : [Environment](Twig_Environment)

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$twigConfig`

<hr>

#### `produce()`
##### Return type : [Environment](Twig_Environment)

<hr>

#### `addDefaults()`
##### Parameters

* [WebServer](Thor_Web_WebServer) `$server`
* [Router](Thor_Http_Routing_Router) `$router`

##### Return type : `self`

<hr>


