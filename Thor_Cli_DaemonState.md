# DaemonState `final class`

**Namesepace** : `Thor\Cli\DaemonState`

Represents the current state of a Thor daemon.

## Public methods

### function __construct : 


#### Parameters

* Thor\Cli\Daemon $daemon

### function getFileName : string
Gets the configuration filepath of the daemon bound with this state object.

### function getPid : ?string
Gets system PID of the daemon. Returns null if the daemon is not running.

The PID is loaded from the state file at load(), this value can be outdated at the moment it is read.

### function setPid : void
Sets the system PID. It does not **change** the PID :
this method is used to update the daemon state.

#### Parameters

* ?string $pid

### function load : void
Loads the current state of the daemon from state file.

### function write : void
Writes the state of the daemon in the state file.

### function error : void
Sets the error field. Set to null to disable error.

#### Parameters

* ?string $errorMessage

### function getError : ?string
Gets the last error of this daemon.

### function setRunning : void
Sets the running state of the daemon.

If set to true, the lastRun field will also be set.

#### Parameters

* bool $running

### function isRunning : bool
Returns true if the daemon is now running.

### function getNextRun : ?DateTime


### function getLastRun : ?DateTime


### function setLastRun : void
Sets the lastRun field.

#### Parameters

* ?DateTime $lastRun

### function setNextRun : void
Sets the lastRun field.

#### Parameters

* ?DateTime $nextRun


