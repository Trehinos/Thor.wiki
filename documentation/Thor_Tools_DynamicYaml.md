# DynamicYaml `final class`

**Namesepace** : `Thor\Tools\DynamicYaml`



## Static methods

### function withAutoContext : array


#### Parameters

* string $filename
* ?string $key = null
* ?callable $selector = null
* Thor\Tools\PlaceholderFormat $format = (not string)

### function fromFile : array


#### Parameters

* string $filename
* callable|array $context = []
* Thor\Tools\PlaceholderFormat $format = (not string)

### function interpolateData : array


#### Parameters

* array $data
* array $context
* Thor\Tools\PlaceholderFormat $format

### function interpolate : array|string


#### Parameters

* string $string
* array $context
* Thor\Tools\PlaceholderFormat $placeholder


## Public methods

### function withAutoContext : array


#### Parameters

* string $filename
* ?string $key = null
* ?callable $selector = null
* Thor\Tools\PlaceholderFormat $format = (not string)

### function fromFile : array


#### Parameters

* string $filename
* callable|array $context = []
* Thor\Tools\PlaceholderFormat $format = (not string)


