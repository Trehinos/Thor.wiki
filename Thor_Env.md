# Env `enum`

> **FQN** : `Thor\Env`  
> **Implements** : `UnitEnum`, `BackedEnum`  

  Defines all valid Thor environments.

## Summary

### Cases

* `DEV` = DEV  
    Developpement env. Everything is logged, all errors are dumped.
* `DEBUG` = DEBUG  
    Debug env. Errors and debug info ares logged, all errors are dumped.
* `PROD` = PROD  
    Production env. Errors are logged, errors are silenced.
### Public properties

* $name `:string`
* $value `:string`

### Static methods

* [cases](#cases)()
* [from](#from)()
* [tryFrom](#tryFrom)()

## Details

### Static methods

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


