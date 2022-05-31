# Configurations `final class`

**Namesepace** : `Thor\Framework\Factories\Configurations`

This class loads configuration files from thor/res/{static/config}/*yml files
and keep their in memory accessible statically.

## Static methods

### function getDaemonsConfig()
Gets the configuration of a daemon.

If no filename is given, loads all daemons configurations.

#### Parameters

* ?string $fileName = null

#### Return type

Thor\Configuration\Configuration### function getWebConfiguration()
Loads the configuration for Web context (index.php entry point).

#### Return type

Thor\Configuration\Configuration### function getHttpConfiguration()
Loads the configuration for Http context (api.php entry point).

#### Return type

Thor\Configuration\Configuration### function getBaseConfiguration()


#### Return type

Thor\Configuration\Configuration### function getConsoleConfiguration()
Loads the configuration for Console context (thor.php entry point).

#### Return type

Thor\Configuration\Configuration
## Public methods

### function getDaemonsConfig()
Gets the configuration of a daemon.

If no filename is given, loads all daemons configurations.

#### Parameters

* ?string $fileName = null

#### Return type

Thor\Configuration\Configuration### function getWebConfiguration()
Loads the configuration for Web context (index.php entry point).

#### Return type

Thor\Configuration\Configuration### function getHttpConfiguration()
Loads the configuration for Http context (api.php entry point).

#### Return type

Thor\Configuration\Configuration### function getBaseConfiguration()


#### Return type

Thor\Configuration\Configuration### function getConsoleConfiguration()
Loads the configuration for Console context (thor.php entry point).

#### Return type

Thor\Configuration\Configuration
