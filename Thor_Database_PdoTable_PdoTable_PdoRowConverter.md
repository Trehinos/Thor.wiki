# PdoRowConverter `final class`

> **FQN** : `Thor\Database\PdoTable\PdoTable\PdoRowConverter`  

  This class is made to convert various forms of data around PdoRowInterface.  
 Converts :  - `PdoRowInterface` `<->` array  - `PdoRowInterface` `<->` json string

## Summary

### Static methods

* [fromJson](#fromJson)()
* [fromArray](#fromArray)()

### Public methods

* [__construct](#__construct)()
* [get](#get)() :  Gets the instantiated PdoRow...
* [toJson](#toJson)() :  Gets the json string of the current PdoRow...
* [toArray](#toArray)()

## Details

### Static methods

#### `fromJson()`
##### Parameters

* `string` `$className`
* `string` `$json`
* `mixed` `$constructorArguments = ""`

##### Return type : `self`

<hr>

#### `fromArray()`
##### Parameters

* `string` `$className`
* `array` `$data`
* `mixed` `$constructorArguments = ""`

##### Return type : `self`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [PdoRowInterface](Thor_Database_PdoTable_PdoTable_PdoRowInterface) `$pdoRow`

<hr>

#### `get()`
  Gets the instantiated PdoRow.

##### Return type : [PdoRowInterface](Thor_Database_PdoTable_PdoTable_PdoRowInterface)

<hr>

#### `toJson()`
  Gets the json string of the current PdoRow.

##### Return type : `string`

<hr>

#### `toArray()`
##### Return type : `array`

<hr>


