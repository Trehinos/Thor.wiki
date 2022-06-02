# Configurations `final class`

> **FQN** : `Thor\Framework\Factories\Configurations`  

  This class loads configuration files from thor/res/{static/config}/*yml files  and keep their in memory accessible statically.

## Summary

### Static methods

* [getDaemonsConfig](#getDaemonsConfig)() :  Gets the configuration of a daemon...
* [getWebConfiguration](#getWebConfiguration)() :  Loads the configuration for Web context (index...
* [getHttpConfiguration](#getHttpConfiguration)() :  Loads the configuration for Http context (api...
* [getBaseConfiguration](#getBaseConfiguration)()
* [getConsoleConfiguration](#getConsoleConfiguration)() :  Loads the configuration for Console context (thor...

## Details

### Static methods

#### `getDaemonsConfig()`
  Gets the configuration of a daemon.  
 If no filename is given, loads all daemons configurations.

##### Parameters

* `?string` `$fileName = null`

##### Return type : [Configuration](Thor_Configuration_Configuration)

<hr>

#### `getWebConfiguration()`
  Loads the configuration for Web context (index.php entry point).

##### Return type : [Configuration](Thor_Configuration_Configuration)

<hr>

#### `getHttpConfiguration()`
  Loads the configuration for Http context (api.php entry point).

##### Return type : [Configuration](Thor_Configuration_Configuration)

<hr>

#### `getBaseConfiguration()`
##### Return type : [Configuration](Thor_Configuration_Configuration)

<hr>

#### `getConsoleConfiguration()`
  Loads the configuration for Console context (thor.php entry point).

##### Return type : [Configuration](Thor_Configuration_Configuration)

<hr>


