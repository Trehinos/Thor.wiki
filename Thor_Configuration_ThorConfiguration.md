# ThorConfiguration `final class`

**Namespace** : `Thor\Configuration\ThorConfiguration`

## Static methods

* [get](#get)()1
* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder.  
  If true, search in the res/static/ folder.
* [loadYml](#loadYml)()1
* [writeTo](#writeTo)()1

## Public methods

* [__construct](#__construct)()1
* [thorKernel](#thorKernel)()1
* [appVendor](#appVendor)()1
* [appName](#appName)()1
* [appVersion](#appVersion)()1
* [appVersionName](#appVersionName)()1
* [env](#env)()1
* [lang](#lang)()1
* [timezone](#timezone)()1
* [logPath](#logPath)()1
* [get](#get)()1
* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder.  
  If true, search in the res/static/ folder.
* [loadYml](#loadYml)()1
* [writeTo](#writeTo)()1
* [merge](#merge)()1
* [offsetExists](#offsetExists)()1
* [offsetGet](#offsetGet)()1
* [offsetSet](#offsetSet)()1
* [offsetUnset](#offsetUnset)()1
* [append](#append)()1
* [getArrayCopy](#getArrayCopy)()1
* [count](#count)()1
* [getFlags](#getFlags)()1
* [setFlags](#setFlags)()1
* [asort](#asort)()1
* [ksort](#ksort)()1
* [uasort](#uasort)()1
* [uksort](#uksort)()1
* [natsort](#natsort)()1
* [natcasesort](#natcasesort)()1
* [unserialize](#unserialize)()1
* [serialize](#serialize)()1
* [__serialize](#__serialize)()1
* [__unserialize](#__unserialize)()1
* [getIterator](#getIterator)()1
* [exchangeArray](#exchangeArray)()1
* [setIteratorClass](#setIteratorClass)()1
* [getIteratorClass](#getIteratorClass)()1
* [__debugInfo](#__debugInfo)()1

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
#### Parameters

* `?string $thorKernel = null`

#### Return type : ``

### `thorKernel()`
#### Return type : `?string`

### `appVendor()`
#### Return type : `string`

### `appName()`
#### Return type : `string`

### `appVersion()`
#### Return type : `string`

### `appVersionName()`
#### Return type : `string`

### `env()`
#### Return type : `?Thor\Env`

### `lang()`
#### Return type : `string`

### `timezone()`
#### Return type : `string`

### `logPath()`
#### Return type : `string`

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

#### Return type : ``

### `offsetGet()`
#### Parameters

* `mixed $key`

#### Return type : ``

### `offsetSet()`
#### Parameters

* `mixed $key`
* `mixed $value`

#### Return type : ``

### `offsetUnset()`
#### Parameters

* `mixed $key`

#### Return type : ``

### `append()`
#### Parameters

* `mixed $value`

#### Return type : ``

### `getArrayCopy()`
#### Return type : ``

### `count()`
#### Return type : ``

### `getFlags()`
#### Return type : ``

### `setFlags()`
#### Parameters

* `int $flags`

#### Return type : ``

### `asort()`
#### Parameters

* `int $flags = 0`

#### Return type : ``

### `ksort()`
#### Parameters

* `int $flags = 0`

#### Return type : ``

### `uasort()`
#### Parameters

* `callable $callback`

#### Return type : ``

### `uksort()`
#### Parameters

* `callable $callback`

#### Return type : ``

### `natsort()`
#### Return type : ``

### `natcasesort()`
#### Return type : ``

### `unserialize()`
#### Parameters

* `string $data`

#### Return type : ``

### `serialize()`
#### Return type : ``

### `__serialize()`
#### Return type : ``

### `__unserialize()`
#### Parameters

* `array $data`

#### Return type : ``

### `getIterator()`
#### Return type : ``

### `exchangeArray()`
#### Parameters

* `object|array $array`

#### Return type : ``

### `setIteratorClass()`
#### Parameters

* `string $iteratorClass`

#### Return type : ``

### `getIteratorClass()`
#### Return type : ``

### `__debugInfo()`
#### Return type : ``


