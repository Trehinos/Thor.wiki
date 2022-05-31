# Thor\Debug\LogLevel  

## INFO (dev)
Interesting events.

## NOTICE (dev)
Normal but significant events.

## DEBUG
Detailed debug information.

## WARNING
Exceptional occurrences that are not errors.

## ERROR
Runtime errors to be logged

## CRITICAL
Critical condition.

Application component unavailable, unexpected exception.

## ALERT
Action must be taken immediately.

Example: Entire website down, database unavailable, etc. This should
trigger the SMS alerts and wake you up.

## EMERGENCY
System is unusable.  

## Implements:
UnitEnum, BackedEnum



## Methods

| Name | Description |
|------|-------------|
|[cases](#loglevelcases)||
|[from](#loglevelfrom)||
|[fromEnv](#loglevelfromenv)|Returns **minimum** LogLevel according to En :
 - DEV --> INFO
 - DEBUG --> DEBUG
 - PROD --> ERROR.|
|[tryFrom](#logleveltryfrom)||




### LogLevel::cases  

**Description**

```php
 cases (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### LogLevel::from  

**Description**

```php
 from (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### LogLevel::fromEnv  

**Description**

```php
public static fromEnv (\Env $env)
```

Returns **minimum** LogLevel according to En :
 - DEV --> INFO
 - DEBUG --> DEBUG
 - PROD --> ERROR. 

 

**Parameters**

* `(\Env) $env`

**Return Values**

`static`




<hr />


### LogLevel::tryFrom  

**Description**

```php
 tryFrom (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

