# Automaton `abstract class`

**Namesepace** : `Thor\Cli\Automaton`



## Static methods

* [instantiate](#instantiate)() : Instantiate a Daemon from an array.  
  The array SHOULD be a Yaml::parseFile() result of a daemon YML file.


## Public methods

* [execute](#execute)() : 

* [init](#init)() : 

* [before](#before)() : 

* [after](#after)() : 

* [load](#load)() : 

* [one](#one)() : 

* [__construct](#__construct)() : Construct a new Daemon.

* [instantiate](#instantiate)() : Instantiate a Daemon from an array.  
  The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

* [getName](#getName)() : Returns the daemon name (MUST match the filename)

* [getPeriodicity](#getPeriodicity)() : Get daemon periodicity.

* [isActive](#isActive)() : Returns true if it is active.  
  A daemon is active if it is enabled and during it's activation period.

* [isNowRunnable](#isNowRunnable)() : Returns true if it is active and lastTime + periodicity > now.

* [isEnabled](#isEnabled)() : Returns true if the daemon is enabled.

* [getStartToday](#getStartToday)() : Gets the start of the active period of the daemon today.

* [getEndToday](#getEndToday)() : Gets the end of the active period of the daemon today.

* [executeIfRunnable](#executeIfRunnable)() : Execute the daemon if it is runnable.  
  In case of a Throwable is caught, it writes it in the state file
and throws it again.


## Static methods

### `instantiate()`
Instantiate a Daemon from an array.  
  The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

#### Parameters

* `array $info`

#### Return type : `Thor\Cli\Daemon`


## Public methods

### `execute()`


#### Return type : `void`

### `init()`


#### Return type : `void`

### `before()`


#### Return type : `void`

### `after()`


#### Return type : `void`

### `load()`


#### Return type : `array`

### `one()`


#### Parameters

* `mixed $item`

#### Return type : `bool`

### `__construct()`
Construct a new Daemon.

#### Parameters

* `string $name`
* `int $periodicityInMinutes`
* `string $startHi = "000000"`
* `string $endHi = "235959"`
* `bool $enabled = false`

#### Return type : ``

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

#### Return type : `void`


