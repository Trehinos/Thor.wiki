# Configurations `final class`

**Namesepace** : `Thor\Framework\Factories\Configurations`

This class loads configuration files from thor/res/{static/config}/*yml files
and keep their in memory accessible statically.

## Static methods

* [getDaemonsConfig](#getDaemonsConfig)() : Gets the configuration of a daemon.  
  If no filename is given, loads all daemons configurations.

* [getWebConfiguration](#getWebConfiguration)() : Loads the configuration for Web context (index.php entry point).

* [getHttpConfiguration](#getHttpConfiguration)() : Loads the configuration for Http context (api.php entry point).

* [getBaseConfiguration](#getBaseConfiguration)() : 

* [getConsoleConfiguration](#getConsoleConfiguration)() : Loads the configuration for Console context (thor.php entry point).


## Public methods

* [getDaemonsConfig](#getDaemonsConfig)() : Gets the configuration of a daemon.  
  If no filename is given, loads all daemons configurations.

* [getWebConfiguration](#getWebConfiguration)() : Loads the configuration for Web context (index.php entry point).

* [getHttpConfiguration](#getHttpConfiguration)() : Loads the configuration for Http context (api.php entry point).

* [getBaseConfiguration](#getBaseConfiguration)() : 

* [getConsoleConfiguration](#getConsoleConfiguration)() : Loads the configuration for Console context (thor.php entry point).


## Static methods

### `getDaemonsConfig()`
Gets the configuration of a daemon.  
  If no filename is given, loads all daemons configurations.

#### Parameters

* `?string $fileName = null`

#### Return type : `Thor\Configuration\Configuration`

### `getWebConfiguration()`
Loads the configuration for Web context (index.php entry point).

#### Return type : `Thor\Configuration\Configuration`

### `getHttpConfiguration()`
Loads the configuration for Http context (api.php entry point).

#### Return type : `Thor\Configuration\Configuration`

### `getBaseConfiguration()`


#### Return type : `Thor\Configuration\Configuration`

### `getConsoleConfiguration()`
Loads the configuration for Console context (thor.php entry point).

#### Return type : `Thor\Configuration\Configuration`


## Public methods

### `getDaemonsConfig()`
Gets the configuration of a daemon.  
  If no filename is given, loads all daemons configurations.

#### Parameters

* `?string $fileName = null`

#### Return type : `Thor\Configuration\Configuration`

### `getWebConfiguration()`
Loads the configuration for Web context (index.php entry point).

#### Return type : `Thor\Configuration\Configuration`

### `getHttpConfiguration()`
Loads the configuration for Http context (api.php entry point).

#### Return type : `Thor\Configuration\Configuration`

### `getBaseConfiguration()`


#### Return type : `Thor\Configuration\Configuration`

### `getConsoleConfiguration()`
Loads the configuration for Console context (thor.php entry point).

#### Return type : `Thor\Configuration\Configuration`


