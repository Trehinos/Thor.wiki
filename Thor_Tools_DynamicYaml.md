# DynamicYaml `final class`

**Namespace** : `Thor\Tools\DynamicYaml`

## Static methods

* [withAutoContext](#withAutoContext)()
* [fromFile](#fromFile)()
* [interpolateData](#interpolateData)()
* [interpolate](#interpolate)()

## Public methods

* [withAutoContext](#withAutoContext)()
* [fromFile](#fromFile)()

## Static methods

### `withAutoContext()`
#### Parameters

* `string $filename`
* `?string $key = null`
* `?callable $selector = null`
* `Thor\Tools\PlaceholderFormat $format = (...)`

#### Return type : `array`

<hr>

### `fromFile()`
#### Parameters

* `string $filename`
* `callable|array $context = []`
* `Thor\Tools\PlaceholderFormat $format = (...)`

#### Return type : `array`

<hr>

### `interpolateData()`
#### Parameters

* `array $data`
* `array $context`
* `Thor\Tools\PlaceholderFormat $format`

#### Return type : `array`

<hr>

### `interpolate()`
#### Parameters

* `string $string`
* `array $context`
* `Thor\Tools\PlaceholderFormat $placeholder`

#### Return type : `array|string`

<hr>


## Public methods

### `withAutoContext()`
#### Parameters

* `string $filename`
* `?string $key = null`
* `?callable $selector = null`
* `Thor\Tools\PlaceholderFormat $format = (...)`

#### Return type : `array`

<hr>

### `fromFile()`
#### Parameters

* `string $filename`
* `callable|array $context = []`
* `Thor\Tools\PlaceholderFormat $format = (...)`

#### Return type : `array`

<hr>


