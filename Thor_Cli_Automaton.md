# Automaton `abstract class`

**Namesepace** : `Thor\Cli\Automaton`



## Static methods

### function instantiate : Thor\Cli\Daemon
Instantiate a Daemon from an array.

The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

#### Parameters

* array $info


## Public methods

### function execute : void


### function init : void


### function before : void


### function after : void


### function load : array


### function one : bool


#### Parameters

* mixed $item

### function __construct : 
Construct a new Daemon.

#### Parameters

* string $name
* int $periodicityInMinutes
* string $startHi = "000000"
* string $endHi = "235959"
* bool $enabled = false

### function instantiate : Thor\Cli\Daemon
Instantiate a Daemon from an array.

The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

#### Parameters

* array $info

### function getName : string
Returns the daemon name (MUST match the filename)

### function getPeriodicity : int
Get daemon periodicity.

### function isActive : bool
Returns true if it is active.

A daemon is active if it is enabled and during it's activation period.

### function isNowRunnable : bool
Returns true if it is active and lastTime + periodicity > now.

#### Parameters

* ?DateTime $nextTime = null

### function isEnabled : bool
Returns true if the daemon is enabled.

### function getStartToday : DateTime
Gets the start of the active period of the daemon today.

### function getEndToday : DateTime
Gets the end of the active period of the daemon today.

### function executeIfRunnable : void
Execute the daemon if it is runnable.

In case of a Throwable is caught, it writes it in the state file
and throws it again.

#### Parameters

* Thor\Cli\DaemonState $state
* bool $force = false


