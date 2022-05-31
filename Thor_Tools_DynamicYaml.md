# DynamicYaml `final class`

**Namespace** : `Thor\Tools\DynamicYaml`

## Static methods

* [withAutoContext](#withAutoContext)()1
* [fromFile](#fromFile)()1
* [interpolateData](#interpolateData)()1
* [interpolate](#interpolate)()1

## Public methods

* [withAutoContext](#withAutoContext)()1
* [fromFile](#fromFile)()1

## Static methods

### `withAutoContext()`
#### Parameters

* `string $filename`
* `?string $key = null`
* `?callable $selector = null`
* `Thor\Tools\PlaceholderFormat $format = (...)`

#### Return type : `array`

### `fromFile()`
#### Parameters

* `string $filename`
* `callable|array $context = []`
* `Thor\Tools\PlaceholderFormat $format = (...)`

#### Return type : `array`

### `interpolateData()`
#### Parameters

* `array $data`
* `array $context`
* `Thor\Tools\PlaceholderFormat $format`

#### Return type : `array`

### `interpolate()`
#### Parameters

* `string $string`
* `array $context`
* `Thor\Tools\PlaceholderFormat $placeholder`

#### Return type : `array|string`


## Public methods

### `withAutoContext()`
#### Parameters

* `string $filename`
* `?string $key = null`
* `?callable $selector = null`
* `Thor\Tools\PlaceholderFormat $format = (...)`

#### Return type : `array`

### `fromFile()`
#### Parameters

* `string $filename`
* `callable|array $context = []`
* `Thor\Tools\PlaceholderFormat $format = (...)`

#### Return type : `array`


