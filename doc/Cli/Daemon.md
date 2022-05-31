# Thor\Cli\Daemon  

Describes a Thor Daemon defined in `thor/res/static/daemons/*`.

The daemon $name MUST match the filename.  

## Implements:
Thor\Executable



## Methods

| Name | Description |
|------|-------------|
|[__construct](#daemon__construct)|Construct a new Daemon.|
|[execute](#daemonexecute)|Executes the process.|
|[executeIfRunnable](#daemonexecuteifrunnable)|Execute the daemon if it is runnable.|
|[getEndToday](#daemongetendtoday)|Gets the end of the active period of the daemon today.|
|[getName](#daemongetname)|Returns the daemon name (MUST match the filename)|
|[getPeriodicity](#daemongetperiodicity)|Get daemon periodicity.|
|[getStartToday](#daemongetstarttoday)|Gets the start of the active period of the daemon today.|
|[instantiate](#daemoninstantiate)|Instantiate a Daemon from an array.|
|[isActive](#daemonisactive)|Returns true if it is active.|
|[isEnabled](#daemonisenabled)|Returns true if the daemon is enabled.|
|[isNowRunnable](#daemonisnowrunnable)|Returns true if it is active and lastTime + periodicity > now.|




### Daemon::__construct  

**Description**

```php
public __construct (string $name, int $periodicityInMinutes, string $startHi, string $endHi, bool $enabled)
```

Construct a new Daemon. 

 

**Parameters**

* `(string) $name`
* `(int) $periodicityInMinutes`
* `(string) $startHi`
* `(string) $endHi`
* `(bool) $enabled`

**Return Values**

`void`


<hr />


### Daemon::execute  

**Description**

```php
public execute (void)
```

Executes the process. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`




<hr />


### Daemon::executeIfRunnable  

**Description**

```php
final public executeIfRunnable (\DaemonState $state, bool $force)
```

Execute the daemon if it is runnable. 

In case of a Throwable is caught, it writes it in the state file  
and throws it again. 

**Parameters**

* `(\DaemonState) $state`
* `(bool) $force`

**Return Values**

`void`


**Throws Exceptions**


`\Throwable`


<hr />


### Daemon::getEndToday  

**Description**

```php
final public getEndToday (void)
```

Gets the end of the active period of the daemon today. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\DateTime`




<hr />


### Daemon::getName  

**Description**

```php
public getName (void)
```

Returns the daemon name (MUST match the filename) 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### Daemon::getPeriodicity  

**Description**

```php
public getPeriodicity (void)
```

Get daemon periodicity. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`int`

> in minutes


<hr />


### Daemon::getStartToday  

**Description**

```php
final public getStartToday (void)
```

Gets the start of the active period of the daemon today. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\DateTime`




<hr />


### Daemon::instantiate  

**Description**

```php
final public static instantiate (array $info)
```

Instantiate a Daemon from an array. 

The array SHOULD be a Yaml::parseFile() result of a daemon YML file. 

**Parameters**

* `(array) $info`

**Return Values**

`\Daemon`




<hr />


### Daemon::isActive  

**Description**

```php
public isActive (void)
```

Returns true if it is active. 

A daemon is active if it is enabled and during it's activation period. 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### Daemon::isEnabled  

**Description**

```php
public isEnabled (void)
```

Returns true if the daemon is enabled. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### Daemon::isNowRunnable  

**Description**

```php
public isNowRunnable (\DateTime|null $nextTime)
```

Returns true if it is active and lastTime + periodicity > now. 

 

**Parameters**

* `(\DateTime|null) $nextTime`

**Return Values**

`bool`




<hr />

