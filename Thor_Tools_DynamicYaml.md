# DynamicYaml `final class`

**Namesepace** : `Thor\Tools\DynamicYaml`



## Static methods

### function withAutoContext()


#### Parameters

* string $filename
* ?string $key = null
* ?callable $selector = null
* Thor\Tools\PlaceholderFormat $format = (not string)

#### Return type

array### function fromFile()


#### Parameters

* string $filename
* callable|array $context = []
* Thor\Tools\PlaceholderFormat $format = (not string)

#### Return type

array### function interpolateData()


#### Parameters

* array $data
* array $context
* Thor\Tools\PlaceholderFormat $format

#### Return type

array### function interpolate()


#### Parameters

* string $string
* array $context
* Thor\Tools\PlaceholderFormat $placeholder

#### Return type

array|string
## Public methods

### function withAutoContext()


#### Parameters

* string $filename
* ?string $key = null
* ?callable $selector = null
* Thor\Tools\PlaceholderFormat $format = (not string)

#### Return type

array### function fromFile()


#### Parameters

* string $filename
* callable|array $context = []
* Thor\Tools\PlaceholderFormat $format = (not string)

#### Return type

array
