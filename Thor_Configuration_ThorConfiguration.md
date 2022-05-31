# ThorConfiguration `final class`

**Namesepace** : `Thor\Configuration\ThorConfiguration`



## Static methods

* [get](#get)() : 

* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder.  
  If true, search in the res/static/ folder.

* [loadYml](#loadYml)() : 

* [writeTo](#writeTo)() : 


## Public methods

* [__construct](#__construct)() : 

* [thorKernel](#thorKernel)() : 

* [appVendor](#appVendor)() : 

* [appName](#appName)() : 

* [appVersion](#appVersion)() : 

* [appVersionName](#appVersionName)() : 

* [env](#env)() : 

* [lang](#lang)() : 

* [timezone](#timezone)() : 

* [logPath](#logPath)() : 

* [get](#get)() : 

* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder.  
  If true, search in the res/static/ folder.

* [loadYml](#loadYml)() : 

* [writeTo](#writeTo)() : 

* [merge](#merge)() : 

* [offsetExists](#offsetExists)() : 

* [offsetGet](#offsetGet)() : 

* [offsetSet](#offsetSet)() : 

* [offsetUnset](#offsetUnset)() : 

* [append](#append)() : 

* [getArrayCopy](#getArrayCopy)() : 

* [count](#count)() : 

* [getFlags](#getFlags)() : 

* [setFlags](#setFlags)() : 

* [asort](#asort)() : 

* [ksort](#ksort)() : 

* [uasort](#uasort)() : 

* [uksort](#uksort)() : 

* [natsort](#natsort)() : 

* [natcasesort](#natcasesort)() : 

* [unserialize](#unserialize)() : 

* [serialize](#serialize)() : 

* [__serialize](#__serialize)() : 

* [__unserialize](#__unserialize)() : 

* [getIterator](#getIterator)() : 

* [exchangeArray](#exchangeArray)() : 

* [setIteratorClass](#setIteratorClass)() : 

* [getIteratorClass](#getIteratorClass)() : 

* [__debugInfo](#__debugInfo)() : 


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


