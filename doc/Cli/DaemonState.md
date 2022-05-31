# Thor\Cli\DaemonState  

Represents the current state of a Thor daemon.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#daemonstate__construct)||
|[error](#daemonstateerror)|Sets the error field. Set to null to disable error.|
|[getError](#daemonstategeterror)|Gets the last error of this daemon.|
|[getFileName](#daemonstategetfilename)|Gets the configuration filepath of the daemon bound with this state object.|
|[getLastRun](#daemonstategetlastrun)||
|[getNextRun](#daemonstategetnextrun)||
|[getPid](#daemonstategetpid)|Gets system PID of the daemon. Returns null if the daemon is not running.|
|[isRunning](#daemonstateisrunning)|Returns true if the daemon is now running.|
|[load](#daemonstateload)|Loads the current state of the daemon from state file.|
|[setLastRun](#daemonstatesetlastrun)|Sets the lastRun field.|
|[setNextRun](#daemonstatesetnextrun)|Sets the lastRun field.|
|[setPid](#daemonstatesetpid)|Sets the system PID. It does not **change** the PID :
this method is used to update the daemon state.|
|[setRunning](#daemonstatesetrunning)|Sets the running state of the daemon.|
|[write](#daemonstatewrite)|Writes the state of the daemon in the state file.|




### DaemonState::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::error  

**Description**

```php
public error (void)
```

Sets the error field. Set to null to disable error. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::getError  

**Description**

```php
public getError (void)
```

Gets the last error of this daemon. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::getFileName  

**Description**

```php
public getFileName (void)
```

Gets the configuration filepath of the daemon bound with this state object. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::getLastRun  

**Description**

```php
 getLastRun (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::getNextRun  

**Description**

```php
 getNextRun (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::getPid  

**Description**

```php
public getPid (void)
```

Gets system PID of the daemon. Returns null if the daemon is not running. 

The PID is loaded from the state file at load(), this value can be outdated at the moment it is read. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::isRunning  

**Description**

```php
public isRunning (void)
```

Returns true if the daemon is now running. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::load  

**Description**

```php
public load (void)
```

Loads the current state of the daemon from state file. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::setLastRun  

**Description**

```php
public setLastRun (void)
```

Sets the lastRun field. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::setNextRun  

**Description**

```php
public setNextRun (void)
```

Sets the lastRun field. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::setPid  

**Description**

```php
public setPid (void)
```

Sets the system PID. It does not **change** the PID :
this method is used to update the daemon state. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::setRunning  

**Description**

```php
public setRunning (void)
```

Sets the running state of the daemon. 

If set to true, the lastRun field will also be set. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonState::write  

**Description**

```php
public write (void)
```

Writes the state of the daemon in the state file. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

