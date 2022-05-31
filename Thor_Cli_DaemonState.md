# DaemonState `final class`

**Namesepace** : `Thor\Cli\DaemonState`

Represents the current state of a Thor daemon.

## Public methods

### function __construct()


#### Parameters

* Thor\Cli\Daemon $daemon

#### Return type

### function getFileName()
Gets the configuration filepath of the daemon bound with this state object.

#### Return type

string### function getPid()
Gets system PID of the daemon. Returns null if the daemon is not running.

The PID is loaded from the state file at load(), this value can be outdated at the moment it is read.

#### Return type

?string### function setPid()
Sets the system PID. It does not **change** the PID :
this method is used to update the daemon state.

#### Parameters

* ?string $pid

#### Return type

void### function load()
Loads the current state of the daemon from state file.

#### Return type

void### function write()
Writes the state of the daemon in the state file.

#### Return type

void### function error()
Sets the error field. Set to null to disable error.

#### Parameters

* ?string $errorMessage

#### Return type

void### function getError()
Gets the last error of this daemon.

#### Return type

?string### function setRunning()
Sets the running state of the daemon.

If set to true, the lastRun field will also be set.

#### Parameters

* bool $running

#### Return type

void### function isRunning()
Returns true if the daemon is now running.

#### Return type

bool### function getNextRun()


#### Return type

?DateTime### function getLastRun()


#### Return type

?DateTime### function setLastRun()
Sets the lastRun field.

#### Parameters

* ?DateTime $lastRun

#### Return type

void### function setNextRun()
Sets the lastRun field.

#### Parameters

* ?DateTime $nextRun

#### Return type

void
