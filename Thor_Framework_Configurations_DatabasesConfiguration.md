# DatabasesConfiguration `final class`

**Namespace** : `Thor\Framework\Configurations\DatabasesConfiguration`

## Static methods

* [get](#get)()
* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder.  
  If true, search in the res/static/ folder.
* [loadYml](#loadYml)()
* [writeTo](#writeTo)()

## Public methods

* [__construct](#__construct)()
* [getDefault](#getDefault)()
* [getConfigurationOf](#getConfigurationOf)()
* [createPdoCollection](#createPdoCollection)() : Creates the PdoCollection from a configuration array.
* [get](#get)()
* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder.  
  If true, search in the res/static/ folder.
* [loadYml](#loadYml)()
* [writeTo](#writeTo)()
* [merge](#merge)()
* [offsetExists](#offsetExists)()
* [offsetGet](#offsetGet)()
* [offsetSet](#offsetSet)()
* [offsetUnset](#offsetUnset)()
* [append](#append)()
* [getArrayCopy](#getArrayCopy)()
* [count](#count)()
* [getFlags](#getFlags)()
* [setFlags](#setFlags)()
* [asort](#asort)()
* [ksort](#ksort)()
* [uasort](#uasort)()
* [uksort](#uksort)()
* [natsort](#natsort)()
* [natcasesort](#natcasesort)()
* [unserialize](#unserialize)()
* [serialize](#serialize)()
* [__serialize](#__serialize)()
* [__unserialize](#__unserialize)()
* [getIterator](#getIterator)()
* [exchangeArray](#exchangeArray)()
* [setIteratorClass](#setIteratorClass)()
* [getIteratorClass](#getIteratorClass)()
* [__debugInfo](#__debugInfo)()

## Static methods

### `get()`
#### Parameters

* `mixed $args = ""`

#### Return type : `static`

### `fromFile()`
Gets the configuration from a file in the resources' folder.  
  If true, search in the res/static/ folder.

#### Parameters

* `string $name`
* `bool $staticResource = false`

#### Return type : `static`

### `loadYml()`
#### Parameters

* `string $name`
* `bool $staticResource = false`

#### Return type : `array`

### `writeTo()`
#### Parameters

* `Thor\Configuration\Configuration $configuration`
* `string $name`
* `bool $staticResource = false`

#### Return type : `bool`


## Public methods

### `__construct()`
### `getDefault()`
#### Return type : `Thor\Configuration\Configuration`

### `getConfigurationOf()`
#### Parameters

* `string $name`

#### Return type : `?Thor\Configuration\Configuration`

### `createPdoCollection()`
Creates the PdoCollection from a configuration array.

#### Return type : `Thor\Database\PdoExtension\PdoCollection`

### `get()`
#### Parameters

* `mixed $args = ""`

#### Return type : `static`

### `fromFile()`
Gets the configuration from a file in the resources' folder.  
  If true, search in the res/static/ folder.

#### Parameters

* `string $name`
* `bool $staticResource = false`

#### Return type : `static`

### `loadYml()`
#### Parameters

* `string $name`
* `bool $staticResource = false`

#### Return type : `array`

### `writeTo()`
#### Parameters

* `Thor\Configuration\Configuration $configuration`
* `string $name`
* `bool $staticResource = false`

#### Return type : `bool`

### `merge()`
#### Parameters

* `Thor\Configuration\Configuration $configuration`

#### Return type : `static`

### `offsetExists()`
#### Parameters

* `mixed $key`

### `offsetGet()`
#### Parameters

* `mixed $key`

### `offsetSet()`
#### Parameters

* `mixed $key`
* `mixed $value`

### `offsetUnset()`
#### Parameters

* `mixed $key`

### `append()`
#### Parameters

* `mixed $value`

### `getArrayCopy()`
### `count()`
### `getFlags()`
### `setFlags()`
#### Parameters

* `int $flags`

### `asort()`
#### Parameters

* `int $flags = 0`

### `ksort()`
#### Parameters

* `int $flags = 0`

### `uasort()`
#### Parameters

* `callable $callback`

### `uksort()`
#### Parameters

* `callable $callback`

### `natsort()`
### `natcasesort()`
### `unserialize()`
#### Parameters

* `string $data`

### `serialize()`
### `__serialize()`
### `__unserialize()`
#### Parameters

* `array $data`

### `getIterator()`
### `exchangeArray()`
#### Parameters

* `object|array $array`

### `setIteratorClass()`
#### Parameters

* `string $iteratorClass`

### `getIteratorClass()`
### `__debugInfo()`

