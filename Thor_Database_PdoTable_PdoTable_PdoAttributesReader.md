# PdoAttributesReader `final class`

**Namespace** : `Thor\Database\PdoTable\PdoTable\PdoAttributesReader`

Class used to read PdoTable\Attributes of a class extending PdoRowInterface...
## Static methods

* [parseAttributes](#parseAttributes)()
* [_merge](#_merge)()
* [pdoTableInformation](#pdoTableInformation)() : Returns attributes of the specified class...

## Public methods

* [__construct](#__construct)()
* [getAttributes](#getAttributes)() : Returns attributes of the read class...
* [pdoTableInformation](#pdoTableInformation)() : Returns attributes of the specified class...

## Static methods

### `parseAttributes()`
#### Parameters

* `ReflectionClass $rc`

#### Return type : `array`

<hr>

### `_merge()`
#### Parameters

* `?Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $tableA`
* `?Thor\Database\PdoTable\PdoTable\Attributes\PdoTable $tableB`
* `array $columnsA`
* `array $columnsB`
* `array $indexA`
* `array $indexB`
* `array $fkA`
* `array $fkB`

#### Return type : `array`

<hr>

### `pdoTableInformation()`
Returns attributes of the specified class.

#### Parameters

* `string $className`

#### Return type : `array`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `string $classname`

<hr>

### `getAttributes()`
Returns attributes of the read class.

#### Return type : `array`

<hr>

### `pdoTableInformation()`
Returns attributes of the specified class.

#### Parameters

* `string $className`

#### Return type : `array`

<hr>


