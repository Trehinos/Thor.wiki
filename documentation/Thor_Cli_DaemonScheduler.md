# DaemonScheduler `final class`

**Namesepace** : `Thor\Cli\DaemonScheduler`

This class is the Kernel of thor daemons.

Its entry point is `thor/bin/daemon.php`.

## Static methods

### function create : static
Creates the DaemonScheduler with the daemons' configuration.

### function createFromConfiguration : static
Creates the DaemonScheduler with the specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config


## Public methods

### function __construct : 


#### Parameters

* array $daemons

### function create : static
Creates the DaemonScheduler with the daemons' configuration.

### function createFromConfiguration : static
Creates the DaemonScheduler with the specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

### function execute : void
Executed by the entry point `thor/bin/daemons.php`.

Usage : php thor/bin/daemons.php [daemonName]

### function executeDaemon : bool
Executes the specified daemon.

#### Parameters

* ?Thor\Cli\Daemon $daemon
* bool $force = false

### function getDaemons : array
Gets daemons of this DaemonScheduler.

### function getDaemon : ?Thor\Cli\Daemon


#### Parameters

* string $daemonName


