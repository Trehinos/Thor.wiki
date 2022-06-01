# Env `enum`

> **FQN** : `Thor\Env`  
> **Implements** : [UnitEnum](UnitEnum), [BackedEnum](BackedEnum)  

Defines all valid Thor environments.

## Cases

* `DEV` = DEV
Developpement env...
* `DEBUG` = DEBUG
Debug env...
* `PROD` = PROD
Production env...
## Public properties

* $name `:string`
* $value `:string`

## Static methods

* [cases](#cases)()
* [from](#from)()
* [tryFrom](#tryFrom)()

## Static methods

### `cases()`
#### Return type : `array`

<hr>

### `from()`
#### Parameters

* `string`|`int` `$value`

#### Return type : `static`

<hr>

### `tryFrom()`
#### Parameters

* `string`|`int` `$value`

#### Return type : `?static`

<hr>


