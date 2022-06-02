# LogLevel `enum`

> **FQN** : `Thor\Debug\LogLevel`  
> **Implements** : `UnitEnum`, `BackedEnum`  

  * `INFO` (dev) : Interesting events.  * `NOTICE` (dev) : Normal but significant events.  * `DEBUG` : Detailed debug information.  * `WARNING` : Exceptional occurrences that are not errors.  * `ERROR` : Runtime errors to be logged  * `CRITICAL` : Critical condition. Application component unavailable, unexpected exception.  * `ALERT` : Action must be taken immediately. Example: Entire website down, database unavailable, etc. This should  trigger the SMS alerts and wake you up.  * `EMERGENCY` : System is unusable.

## Summary

### Cases

* `INFO` = 0  
  
* `NOTICE` = 1  
  
* `DEBUG` = 2  
  
* `WARNING` = 3  
  
* `ERROR` = 4  
  
* `CRITICAL` = 5  
  
* `ALERT` = 6  
  
* `EMERGENCY` = 7  
  
### Public properties

* $name `:string`
* $value `:int`

### Static methods

* [fromEnv](#fromEnv)() :  Returns **minimum** LogLevel according to Env :   - DEV --> INFO   - DEBUG...
* [cases](#cases)()
* [from](#from)()
* [tryFrom](#tryFrom)()

## Details

### Static methods

#### `fromEnv()`
  Returns **minimum** LogLevel according to Env :   - DEV --> INFO   - DEBUG --> DEBUG   - PROD --> ERROR.

##### Parameters

* [Env](Thor_Env) `$env`

##### Return type : `self`

<hr>

#### `cases()`
##### Return type : `array`

<hr>

#### `from()`
##### Parameters

* `string`|`int` `$value`

##### Return type : `static`

<hr>

#### `tryFrom()`
##### Parameters

* `string`|`int` `$value`

##### Return type : `?static`

<hr>


