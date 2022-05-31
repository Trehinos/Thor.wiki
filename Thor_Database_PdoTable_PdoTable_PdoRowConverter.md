# PdoRowConverter `final class`

**Namespace** : `Thor\Database\PdoTable\PdoTable\PdoRowConverter`

This class is made to convert various forms of data around PdoRowInterface...
## Static methods

* [fromJson](#fromJson)()
* [fromArray](#fromArray)()

## Public methods

* [__construct](#__construct)()
* [fromJson](#fromJson)()
* [fromArray](#fromArray)()
* [get](#get)() : Gets the instantiated PdoRow...
* [toJson](#toJson)() : Gets the json string of the current PdoRow...
* [toArray](#toArray)()

## Static methods

### `fromJson()`
#### Parameters

* `string $className`
* `string $json`
* `mixed $constructorArguments = ""`

#### Return type : `self`

<hr>

### `fromArray()`
#### Parameters

* `string $className`
* `array $data`
* `mixed $constructorArguments = ""`

#### Return type : `self`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `Thor\Database\PdoTable\PdoTable\PdoRowInterface $pdoRow`

<hr>

### `fromJson()`
#### Parameters

* `string $className`
* `string $json`
* `mixed $constructorArguments = ""`

#### Return type : `self`

<hr>

### `fromArray()`
#### Parameters

* `string $className`
* `array $data`
* `mixed $constructorArguments = ""`

#### Return type : `self`

<hr>

### `get()`
Gets the instantiated PdoRow.

#### Return type : `Thor\Database\PdoTable\PdoTable\PdoRowInterface`

<hr>

### `toJson()`
Gets the json string of the current PdoRow.

#### Return type : `string`

<hr>

### `toArray()`
#### Return type : `array`

<hr>


