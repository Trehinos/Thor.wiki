# DaemonScheduler `final class`

**Namesepace** : `Thor\Cli\DaemonScheduler`

This class is the Kernel of thor daemons.  
  Its entry point is `thor/bin/daemon.php`.

## Static methods

* [create](#create)() : Creates the DaemonScheduler with the daemons' configuration.

* [createFromConfiguration](#createFromConfiguration)() : Creates the DaemonScheduler with the specified configuration.


## Public methods

* [__construct](#__construct)() : 

* [create](#create)() : Creates the DaemonScheduler with the daemons' configuration.

* [createFromConfiguration](#createFromConfiguration)() : Creates the DaemonScheduler with the specified configuration.

* [execute](#execute)() : Executed by the entry point `thor/bin/daemons.php`.  
  Usage : php thor/bin/daemons.php [daemonName]

* [executeDaemon](#executeDaemon)() : Executes the specified daemon.

* [getDaemons](#getDaemons)() : Gets daemons of this DaemonScheduler.

* [getDaemon](#getDaemon)() : 


## Static methods

### `create()`
Creates the DaemonScheduler with the daemons' configuration.

#### Return type : `static`

### `createFromConfiguration()`
Creates the DaemonScheduler with the specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`


## Public methods

### `__construct()`


#### Parameters

* `array $daemons`

#### Return type : ``

### `create()`
Creates the DaemonScheduler with the daemons' configuration.

#### Return type : `static`

### `createFromConfiguration()`
Creates the DaemonScheduler with the specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

### `execute()`
Executed by the entry point `thor/bin/daemons.php`.  
  Usage : php thor/bin/daemons.php [daemonName]

#### Return type : `void`

### `executeDaemon()`
Executes the specified daemon.

#### Parameters

* `?Thor\Cli\Daemon $daemon`
* `bool $force = false`

#### Return type : `bool`

### `getDaemons()`
Gets daemons of this DaemonScheduler.

#### Return type : `array`

### `getDaemon()`


#### Parameters

* `string $daemonName`

#### Return type : `?Thor\Cli\Daemon`


