# Daemon `abstract class`

> **FQN** : `Thor\Cli\Daemon`  
> **Implements** : [Executable](Thor_Executable)  

  Describes a Thor Daemon defined in `thor/res/static/daemons/*`.  
 The daemon $name MUST match the filename.

## Summary

### Static methods

* [instantiate](#instantiate)() :  Instantiate a Daemon from an array...

### Public methods

* [__construct](#__construct)() :  Construct a new Daemon...
* [getName](#getName)() :  Returns the daemon name (MUST match the filename) ...
* [getPeriodicity](#getPeriodicity)() :  Get daemon periodicity...
* [isActive](#isActive)() :  Returns true if it is active...
* [isNowRunnable](#isNowRunnable)() :  Returns true if it is active and lastTime + periodicity > now...
* [isEnabled](#isEnabled)() :  Returns true if the daemon is enabled...
* [getStartToday](#getStartToday)() :  Gets the start of the active period of the daemon today...
* [getEndToday](#getEndToday)() :  Gets the end of the active period of the daemon today...
* [executeIfRunnable](#executeIfRunnable)() :  Execute the daemon if it is runnable...

## Details

### Static methods

#### `instantiate()`
  Instantiate a Daemon from an array.  
 The array SHOULD be a Yaml::parseFile() result of a daemon YML file.

##### Parameters

* `array` `$info`

##### Return type : [Daemon](Thor_Cli_Daemon)

<hr>


### Public methods

#### `__construct()`
  Construct a new Daemon.

##### Parameters

* `string` `$name`
* `int` `$periodicityInMinutes`
* `string` `$startHi = "000000"`
* `string` `$endHi = "235959"`
* `bool` `$enabled = false`

<hr>

#### `getName()`
  Returns the daemon name (MUST match the filename)

##### Return type : `string`

<hr>

#### `getPeriodicity()`
  Get daemon periodicity.

##### Return type : `int`

<hr>

#### `isActive()`
  Returns true if it is active.  
 A daemon is active if it is enabled and during it's activation period.

##### Return type : `bool`

<hr>

#### `isNowRunnable()`
  Returns true if it is active and lastTime + periodicity > now.

##### Parameters

* `?DateTime` `$nextTime = null`

##### Return type : `bool`

<hr>

#### `isEnabled()`
  Returns true if the daemon is enabled.

##### Return type : `bool`

<hr>

#### `getStartToday()`
  Gets the start of the active period of the daemon today.

##### Return type : `DateTime`

<hr>

#### `getEndToday()`
  Gets the end of the active period of the daemon today.

##### Return type : `DateTime`

<hr>

#### `executeIfRunnable()`
  Execute the daemon if it is runnable.  
 In case of a Throwable is caught, it writes it in the state file  and throws it again.

##### Parameters

* [DaemonState](Thor_Cli_DaemonState) `$state`
* `bool` `$force = false`

<hr>


