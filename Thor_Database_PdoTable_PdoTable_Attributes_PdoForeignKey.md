# PdoForeignKey `class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoForeignKey`

Represents a foreign key between two classes describing SQL tables.

## Public methods

* [__construct](#__construct)() : 

* [getName](#getName)() : Gets the foreign key name.

* [getClassName](#getClassName)() : Gets the bound PdoRowInterface implementor class name.

* [getTargetColumns](#getTargetColumns)() : Gets a list of target column names.

* [getLocalColumns](#getLocalColumns)() : Gets the local columns names of the foreign relation.


## Public methods

### `__construct()`


#### Parameters

* `string $className`
* `array $targetColumns`
* `array $localColumns`
* `?string $name = null`

#### Return type : ``

### `getName()`
Gets the foreign key name.

#### Return type : `string`

### `getClassName()`
Gets the bound PdoRowInterface implementor class name.

#### Return type : `string`

### `getTargetColumns()`
Gets a list of target column names.

#### Return type : `array`

### `getLocalColumns()`
Gets the local columns names of the foreign relation.

#### Return type : `array`


