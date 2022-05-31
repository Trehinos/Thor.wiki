# Daemon `abstract class`

**Namespace** : `Thor\Cli\Daemon`

Describes a Thor Daemon defined in `thor/res/stati
## Static methods

* [instantiate](#instantiate)() : Instantiate a Daemon from an array.
The array SHOU

## Public methods

* [__construct](#__construct)() : Construct a new Daemon.
* [instantiate](#instantiate)() : Instantiate a Daemon from an array.
The array SHOU
* [getName](#getName)() : Returns the daemon name (MUST match the filename)
* [getPeriodicity](#getPeriodicity)() : Get daemon periodicity.
* [isActive](#isActive)() : Returns true if it is active.
A daemon is active i
* [isNowRunnable](#isNowRunnable)() : Returns true if it is active and lastTime + period
* [isEnabled](#isEnabled)() : Returns true if the daemon is enabled.
* [getStartToday](#getStartToday)() : Gets the start of the active period of the daemon 
* [getEndToday](#getEndToday)() : Gets the end of the active period of the daemon to
* [executeIfRunnable](#executeIfRunnable)() : Execute the daemon if it is runnable.
In case of a
* [execute](#execute)() : Executes the process.

## Static methods

### `instantiate()`
Instantiate a Daemon from an array.
The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

#### Parameters

* `array $info`

#### Return type : `Thor\Cli\Daemon`


## Public methods

### `__construct()`
Construct a new Daemon.

#### Parameters

* `string $name`
* `int $periodicityInMinutes`
* `string $startHi = "000000"`
* `string $endHi = "235959"`
* `bool $enabled = false`

### `instantiate()`
Instantiate a Daemon from an array.
The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

#### Parameters

* `array $info`

#### Return type : `Thor\Cli\Daemon`

### `getName()`
Returns the daemon name (MUST match the filename)

#### Return type : `string`

### `getPeriodicity()`
Get daemon periodicity.

#### Return type : `int`

### `isActive()`
Returns true if it is active.
A daemon is active if it is enabled and during it's activation period.

#### Return type : `bool`

### `isNowRunnable()`
Returns true if it is active and lastTime + periodicity > now.

#### Parameters

* `?DateTime $nextTime = null`

#### Return type : `bool`

### `isEnabled()`
Returns true if the daemon is enabled.

#### Return type : `bool`

### `getStartToday()`
Gets the start of the active period of the daemon today.

#### Return type : `DateTime`

### `getEndToday()`
Gets the end of the active period of the daemon today.

#### Return type : `DateTime`

### `executeIfRunnable()`
Execute the daemon if it is runnable.
In case of a Throwable is caught, it writes it in the state file
and throws it again.

#### Parameters

* `Thor\Cli\DaemonState $state`
* `bool $force = false`

### `execute()`
Executes the process.


