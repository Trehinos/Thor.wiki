# DaemonScheduler `final class`

**Namesepace** : `Thor\Cli\DaemonScheduler`

This class is the Kernel of thor daemons.

Its entry point is `thor/bin/daemon.php`.

## Static methods

### function create()
Creates the DaemonScheduler with the daemons' configuration.

#### Return type

static### function createFromConfiguration()
Creates the DaemonScheduler with the specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static
## Public methods

### function __construct()


#### Parameters

* array $daemons

#### Return type

### function create()
Creates the DaemonScheduler with the daemons' configuration.

#### Return type

static### function createFromConfiguration()
Creates the DaemonScheduler with the specified configuration.

#### Parameters

* Thor\Configuration\Configuration $config

#### Return type

static### function execute()
Executed by the entry point `thor/bin/daemons.php`.

Usage : php thor/bin/daemons.php [daemonName]

#### Return type

void### function executeDaemon()
Executes the specified daemon.

#### Parameters

* ?Thor\Cli\Daemon $daemon
* bool $force = false

#### Return type

bool### function getDaemons()
Gets daemons of this DaemonScheduler.

#### Return type

array### function getDaemon()


#### Parameters

* string $daemonName

#### Return type

?Thor\Cli\Daemon
