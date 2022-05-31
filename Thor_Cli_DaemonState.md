# DaemonState `final class`

**Namesepace** : `Thor\Cli\DaemonState`

Represents the current state of a Thor daemon.

## Public methods

* [__construct](#__construct)() : 

* [getFileName](#getFileName)() : Gets the configuration filepath of the daemon bound with this state object.

* [getPid](#getPid)() : Gets system PID of the daemon. Returns null if the daemon is not running.  
  The PID is loaded from the state file at load(), this value can be outdated at the moment it is read.

* [setPid](#setPid)() : Sets the system PID. It does not **change** the PID :
this method is used to update the daemon state.

* [load](#load)() : Loads the current state of the daemon from state file.

* [write](#write)() : Writes the state of the daemon in the state file.

* [error](#error)() : Sets the error field. Set to null to disable error.

* [getError](#getError)() : Gets the last error of this daemon.

* [setRunning](#setRunning)() : Sets the running state of the daemon.  
  If set to true, the lastRun field will also be set.

* [isRunning](#isRunning)() : Returns true if the daemon is now running.

* [getNextRun](#getNextRun)() : 

* [getLastRun](#getLastRun)() : 

* [setLastRun](#setLastRun)() : Sets the lastRun field.

* [setNextRun](#setNextRun)() : Sets the lastRun field.


## Public methods

### `__construct()`


#### Parameters

* `Thor\Cli\Daemon $daemon`

#### Return type : ``

### `getFileName()`
Gets the configuration filepath of the daemon bound with this state object.

#### Return type : `string`

### `getPid()`
Gets system PID of the daemon. Returns null if the daemon is not running.  
  The PID is loaded from the state file at load(), this value can be outdated at the moment it is read.

#### Return type : `?string`

### `setPid()`
Sets the system PID. It does not **change** the PID :
this method is used to update the daemon state.

#### Parameters

* `?string $pid`

#### Return type : `void`

### `load()`
Loads the current state of the daemon from state file.

#### Return type : `void`

### `write()`
Writes the state of the daemon in the state file.

#### Return type : `void`

### `error()`
Sets the error field. Set to null to disable error.

#### Parameters

* `?string $errorMessage`

#### Return type : `void`

### `getError()`
Gets the last error of this daemon.

#### Return type : `?string`

### `setRunning()`
Sets the running state of the daemon.  
  If set to true, the lastRun field will also be set.

#### Parameters

* `bool $running`

#### Return type : `void`

### `isRunning()`
Returns true if the daemon is now running.

#### Return type : `bool`

### `getNextRun()`


#### Return type : `?DateTime`

### `getLastRun()`


#### Return type : `?DateTime`

### `setLastRun()`
Sets the lastRun field.

#### Parameters

* `?DateTime $lastRun`

#### Return type : `void`

### `setNextRun()`
Sets the lastRun field.

#### Parameters

* `?DateTime $nextRun`

#### Return type : `void`


