# DaemonScheduler `final class`

**Namespace** : `Thor\Cli\DaemonScheduler`

This class is the Kernel of thor daemons...
## Static methods

* [create](#create)() : Creates the DaemonScheduler with the daemons' configuration...
* [createFromConfiguration](#createFromConfiguration)() : Creates the DaemonScheduler with the specified configuration...

## Public methods

* [__construct](#__construct)()
* [create](#create)() : Creates the DaemonScheduler with the daemons' configuration...
* [createFromConfiguration](#createFromConfiguration)() : Creates the DaemonScheduler with the specified configuration...
* [execute](#execute)() : Executed by the entry point `thor/bin/daemons...
* [executeDaemon](#executeDaemon)() : Executes the specified daemon...
* [getDaemons](#getDaemons)() : Gets daemons of this DaemonScheduler...
* [getDaemon](#getDaemon)()

## Static methods

### `create()`
Creates the DaemonScheduler with the daemons' configuration.

#### Return type : `static`

<hr>

### `createFromConfiguration()`
Creates the DaemonScheduler with the specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `array $daemons`

<hr>

### `create()`
Creates the DaemonScheduler with the daemons' configuration.

#### Return type : `static`

<hr>

### `createFromConfiguration()`
Creates the DaemonScheduler with the specified configuration.

#### Parameters

* `Thor\Configuration\Configuration $config`

#### Return type : `static`

<hr>

### `execute()`
Executed by the entry point `thor/bin/daemons.php`.

Usage : php thor/bin/daemons.php [daemonName]

<hr>

### `executeDaemon()`
Executes the specified daemon.

#### Parameters

* `?Thor\Cli\Daemon $daemon`
* `bool $force = false`

#### Return type : `bool`

<hr>

### `getDaemons()`
Gets daemons of this DaemonScheduler.

#### Return type : `array`

<hr>

### `getDaemon()`
#### Parameters

* `string $daemonName`

#### Return type : `?Thor\Cli\Daemon`

<hr>


