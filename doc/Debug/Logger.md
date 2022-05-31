# Thor\Debug\Logger  

Logger class for Thor.

Provides a static context to have a unique global Logger object.  

## Implements:
Thor\Debug\LoggerInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#logger__construct)||
|[alert](#loggeralert)||
|[critical](#loggercritical)||
|[debug](#loggerdebug)||
|[emergency](#loggeremergency)||
|[error](#loggererror)||
|[get](#loggerget)|Gets the current static Logger.|
|[getLogLevel](#loggergetloglevel)||
|[info](#loggerinfo)||
|[log](#loggerlog)||
|[logThrowable](#loggerlogthrowable)|Logs a Throwable : the message is written with an LogLevel::ERROR level.|
|[notice](#loggernotice)||
|[setDefaultLogger](#loggersetdefaultlogger)|Sets the static Logger.|
|[warning](#loggerwarning)||
|[write](#loggerwrite)|Writes a message with the static Logger.|
|[writeDebug](#loggerwritedebug)|Writes data encoded into JSON with the static Logger.|




### Logger::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::alert  

**Description**

```php
 alert (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::critical  

**Description**

```php
 critical (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::debug  

**Description**

```php
 debug (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::emergency  

**Description**

```php
 emergency (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::error  

**Description**

```php
 error (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::get  

**Description**

```php
public static get (void)
```

Gets the current static Logger. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::getLogLevel  

**Description**

```php
 getLogLevel (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::info  

**Description**

```php
 info (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::log  

**Description**

```php
 log (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::logThrowable  

**Description**

```php
public static logThrowable (void)
```

Logs a Throwable : the message is written with an LogLevel::ERROR level. 

The details are written with the LogLevel::DEBUG level. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::notice  

**Description**

```php
 notice (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::setDefaultLogger  

**Description**

```php
public static setDefaultLogger (void)
```

Sets the static Logger. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::warning  

**Description**

```php
 warning (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::write  

**Description**

```php
public static write (void)
```

Writes a message with the static Logger. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Logger::writeDebug  

**Description**

```php
public static writeDebug (void)
```

Writes data encoded into JSON with the static Logger. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

