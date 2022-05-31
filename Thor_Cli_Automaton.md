# Automaton `abstract class`

**Namesepace** : `Thor\Cli\Automaton`



## Static methods

### function instantiate()
Instantiate a Daemon from an array.

The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

#### Parameters

* array $info

#### Return type

Thor\Cli\Daemon
## Public methods

### function execute()


#### Return type

void### function init()


#### Return type

void### function before()


#### Return type

void### function after()


#### Return type

void### function load()


#### Return type

array### function one()


#### Parameters

* mixed $item

#### Return type

bool### function __construct()
Construct a new Daemon.

#### Parameters

* string $name
* int $periodicityInMinutes
* string $startHi = "000000"
* string $endHi = "235959"
* bool $enabled = false

#### Return type

### function instantiate()
Instantiate a Daemon from an array.

The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

#### Parameters

* array $info

#### Return type

Thor\Cli\Daemon### function getName()
Returns the daemon name (MUST match the filename)

#### Return type

string### function getPeriodicity()
Get daemon periodicity.

#### Return type

int### function isActive()
Returns true if it is active.

A daemon is active if it is enabled and during it's activation period.

#### Return type

bool### function isNowRunnable()
Returns true if it is active and lastTime + periodicity > now.

#### Parameters

* ?DateTime $nextTime = null

#### Return type

bool### function isEnabled()
Returns true if the daemon is enabled.

#### Return type

bool### function getStartToday()
Gets the start of the active period of the daemon today.

#### Return type

DateTime### function getEndToday()
Gets the end of the active period of the daemon today.

#### Return type

DateTime### function executeIfRunnable()
Execute the daemon if it is runnable.

In case of a Throwable is caught, it writes it in the state file
and throws it again.

#### Parameters

* Thor\Cli\DaemonState $state
* bool $force = false

#### Return type

void
