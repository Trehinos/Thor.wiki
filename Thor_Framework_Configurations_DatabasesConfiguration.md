# DatabasesConfiguration `final class`

**Namespace** : `Thor\Framework\Configurations\DatabasesConfiguration`

## Static methods

* [get](#get)()
* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder...
* [loadYml](#loadYml)()
* [writeTo](#writeTo)()

## Public methods

* [__construct](#__construct)()
* [getDefault](#getDefault)()
* [getConfigurationOf](#getConfigurationOf)()
* [createPdoCollection](#createPdoCollection)() : Creates the PdoCollection from a configuration array...
* [get](#get)()
* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder...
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

<hr>

### `fromFile()`
Gets the configuration from a file in the resources' folder.

If true, search in the res/static/ folder.

#### Parameters

* `string $name`
* `bool $staticResource = false`

#### Return type : `static`

<hr>

### `loadYml()`
#### Parameters

* `string $name`
* `bool $staticResource = false`

#### Return type : `array`

<hr>

### `writeTo()`
#### Parameters

* `Thor\Configuration\Configuration $configuration`
* `string $name`
* `bool $staticResource = false`

#### Return type : `bool`

<hr>


## Public methods

### `__construct()`
<hr>

### `getDefault()`
#### Return type : `Thor\Configuration\Configuration`

<hr>

### `getConfigurationOf()`
#### Parameters

* `string $name`

#### Return type : `?Thor\Configuration\Configuration`

<hr>

### `createPdoCollection()`
Creates the PdoCollection from a configuration array.

#### Return type : `Thor\Database\PdoExtension\PdoCollection`

<hr>

### `get()`
#### Parameters

* `mixed $args = ""`

#### Return type : `static`

<hr>

### `fromFile()`
Gets the configuration from a file in the resources' folder.

If true, search in the res/static/ folder.

#### Parameters

* `string $name`
* `bool $staticResource = false`

#### Return type : `static`

<hr>

### `loadYml()`
#### Parameters

* `string $name`
* `bool $staticResource = false`

#### Return type : `array`

<hr>

### `writeTo()`
#### Parameters

* `Thor\Configuration\Configuration $configuration`
* `string $name`
* `bool $staticResource = false`

#### Return type : `bool`

<hr>

### `merge()`
#### Parameters

* `Thor\Configuration\Configuration $configuration`

#### Return type : `static`

<hr>

### `offsetExists()`
#### Parameters

* `mixed $key`

<hr>

### `offsetGet()`
#### Parameters

* `mixed $key`

<hr>

### `offsetSet()`
#### Parameters

* `mixed $key`
* `mixed $value`

<hr>

### `offsetUnset()`
#### Parameters

* `mixed $key`

<hr>

### `append()`
#### Parameters

* `mixed $value`

<hr>

### `getArrayCopy()`
<hr>

### `count()`
<hr>

### `getFlags()`
<hr>

### `setFlags()`
#### Parameters

* `int $flags`

<hr>

### `asort()`
#### Parameters

* `int $flags = 0`

<hr>

### `ksort()`
#### Parameters

* `int $flags = 0`

<hr>

### `uasort()`
#### Parameters

* `callable $callback`

<hr>

### `uksort()`
#### Parameters

* `callable $callback`

<hr>

### `natsort()`
<hr>

### `natcasesort()`
<hr>

### `unserialize()`
#### Parameters

* `string $data`

<hr>

### `serialize()`
<hr>

### `__serialize()`
<hr>

### `__unserialize()`
#### Parameters

* `array $data`

<hr>

### `getIterator()`
<hr>

### `exchangeArray()`
#### Parameters

* `object|array $array`

<hr>

### `setIteratorClass()`
#### Parameters

* `string $iteratorClass`

<hr>

### `getIteratorClass()`
<hr>

### `__debugInfo()`
<hr>


