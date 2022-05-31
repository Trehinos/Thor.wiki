# Thor\Cli\DaemonScheduler  

This class is the Kernel of thor daemons.

Its entry point is `thor/bin/daemon.php`.  

## Implements:
Thor\KernelInterface, Thor\Executable



## Methods

| Name | Description |
|------|-------------|
|[__construct](#daemonscheduler__construct)||
|[create](#daemonschedulercreate)|Creates the DaemonScheduler with the daemons' configuration.|
|[createFromConfiguration](#daemonschedulercreatefromconfiguration)|Creates the DaemonScheduler with the specified configuration.|
|[execute](#daemonschedulerexecute)|Executed by the entry point `thor/bin/daemons.php`.|
|[executeDaemon](#daemonschedulerexecutedaemon)|Executes the specified daemon.|
|[getDaemon](#daemonschedulergetdaemon)||
|[getDaemons](#daemonschedulergetdaemons)|Gets daemons of this DaemonScheduler.|




### DaemonScheduler::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonScheduler::create  

**Description**

```php
public static create (void)
```

Creates the DaemonScheduler with the daemons' configuration. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonScheduler::createFromConfiguration  

**Description**

```php
public static createFromConfiguration (void)
```

Creates the DaemonScheduler with the specified configuration. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonScheduler::execute  

**Description**

```php
public execute (void)
```

Executed by the entry point `thor/bin/daemons.php`. 

Usage : php thor/bin/daemons.php [daemonName] 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Throwable`


<hr />


### DaemonScheduler::executeDaemon  

**Description**

```php
public executeDaemon (\Daemon|null $daemon, bool $force)
```

Executes the specified daemon. 

 

**Parameters**

* `(\Daemon|null) $daemon`
* `(bool) $force`

**Return Values**

`bool`

> false if ($daemon === null)


**Throws Exceptions**


`\Throwable`


<hr />


### DaemonScheduler::getDaemon  

**Description**

```php
 getDaemon (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DaemonScheduler::getDaemons  

**Description**

```php
public getDaemons (void)
```

Gets daemons of this DaemonScheduler. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Daemon[]`




<hr />

