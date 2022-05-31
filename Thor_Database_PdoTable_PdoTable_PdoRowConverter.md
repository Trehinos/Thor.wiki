# PdoRowConverter `final class`

**Namespace** : `Thor\Database\PdoTable\PdoTable\PdoRowConverter`

This class is made to convert various forms of data around PdoRowInterface.  
  Converts :
- `PdoRowInterface` `<->` array
- `PdoRowInterface` `<->` json string

## Static methods

* [fromJson](#fromJson)()1
* [fromArray](#fromArray)()1

## Public methods

* [__construct](#__construct)()1
* [fromJson](#fromJson)()1
* [fromArray](#fromArray)()1
* [get](#get)() : Gets the instantiated PdoRow.
* [toJson](#toJson)() : Gets the json string of the current PdoRow.
* [toArray](#toArray)()1

## Static methods

### `fromJson()`
#### Parameters

* `string $className`
* `string $json`
* `mixed $constructorArguments = ""`

#### Return type : `self`

### `fromArray()`
#### Parameters

* `string $className`
* `array $data`
* `mixed $constructorArguments = ""`

#### Return type : `self`


## Public methods

### `__construct()`
#### Parameters

* `Thor\Database\PdoTable\PdoTable\PdoRowInterface $pdoRow`

#### Return type : ``

### `fromJson()`
#### Parameters

* `string $className`
* `string $json`
* `mixed $constructorArguments = ""`

#### Return type : `self`

### `fromArray()`
#### Parameters

* `string $className`
* `array $data`
* `mixed $constructorArguments = ""`

#### Return type : `self`

### `get()`
Gets the instantiated PdoRow.

#### Return type : `Thor\Database\PdoTable\PdoTable\PdoRowInterface`

### `toJson()`
Gets the json string of the current PdoRow.

#### Return type : `string`

### `toArray()`
#### Return type : `array`


