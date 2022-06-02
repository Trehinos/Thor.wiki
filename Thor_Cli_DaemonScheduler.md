# DaemonScheduler `final class`

> **FQN** : `Thor\Cli\DaemonScheduler`  
> **Implements** : [KernelInterface](Thor_KernelInterface), [Executable](Thor_Executable)  

  This class is the Kernel of thor daemons.  
 Its entry point is `thor/bin/daemon.php`.

## Summary

### Static methods

* [create](#create)() :  Creates the DaemonScheduler with the daemons' configuration...
* [createFromConfiguration](#createFromConfiguration)() :  Creates the DaemonScheduler with the specified configuration...

### Public methods

* [__construct](#__construct)()
* [execute](#execute)() :  Executed by the entry point `thor/bin/daemons...
* [executeDaemon](#executeDaemon)() :  Executes the specified daemon...
* [getDaemons](#getDaemons)() :  Gets daemons of this DaemonScheduler...
* [getDaemon](#getDaemon)()

## Details

### Static methods

#### `create()`
  Creates the DaemonScheduler with the daemons' configuration.

##### Return type : `static`

<hr>

#### `createFromConfiguration()`
  Creates the DaemonScheduler with the specified configuration.

##### Parameters

* [Configuration](Thor_Configuration_Configuration) `$config`

##### Return type : `static`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* `array` `$daemons`

<hr>

#### `execute()`
  Executed by the entry point `thor/bin/daemons.php`.  
 Usage : php thor/bin/daemons.php [daemonName]

<hr>

#### `executeDaemon()`
  Executes the specified daemon.

##### Parameters

* [Daemon](Thor_Cli_Daemon) `$daemon`
* `bool` `$force = false`

##### Return type : `bool`

<hr>

#### `getDaemons()`
  Gets daemons of this DaemonScheduler.

##### Return type : `array`

<hr>

#### `getDaemon()`
##### Parameters

* `string` `$daemonName`

##### Return type : [Daemon](Thor_Cli_Daemon)

<hr>


