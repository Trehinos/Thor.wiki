# Configurations `final class`

**Namesepace** : `Thor\Framework\Factories\Configurations`

This class loads configuration files from thor/res/{static/config}/*yml files
and keep their in memory accessible statically.

## Static methods

### function getDaemonsConfig : Thor\Configuration\Configuration
Gets the configuration of a daemon.

If no filename is given, loads all daemons configurations.

#### Parameters

* ?string $fileName = null

### function getWebConfiguration : Thor\Configuration\Configuration
Loads the configuration for Web context (index.php entry point).

### function getHttpConfiguration : Thor\Configuration\Configuration
Loads the configuration for Http context (api.php entry point).

### function getBaseConfiguration : Thor\Configuration\Configuration


### function getConsoleConfiguration : Thor\Configuration\Configuration
Loads the configuration for Console context (thor.php entry point).


## Public methods

### function getDaemonsConfig : Thor\Configuration\Configuration
Gets the configuration of a daemon.

If no filename is given, loads all daemons configurations.

#### Parameters

* ?string $fileName = null

### function getWebConfiguration : Thor\Configuration\Configuration
Loads the configuration for Web context (index.php entry point).

### function getHttpConfiguration : Thor\Configuration\Configuration
Loads the configuration for Http context (api.php entry point).

### function getBaseConfiguration : Thor\Configuration\Configuration


### function getConsoleConfiguration : Thor\Configuration\Configuration
Loads the configuration for Console context (thor.php entry point).


