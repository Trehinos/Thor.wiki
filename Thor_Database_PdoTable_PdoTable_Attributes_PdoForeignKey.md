# PdoForeignKey `class`

> **FQN** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoForeignKey`  

  Represents a foreign key between two classes describing SQL tables.

## Attributes

* `#[Attribute(73)]`
## Summary

### Public methods

* [__construct](#__construct)()
* [getName](#getName)() :  Gets the foreign key name...
* [getClassName](#getClassName)() :  Gets the bound PdoRowInterface implementor class name...
* [getTargetColumns](#getTargetColumns)() :  Gets a list of target column names...
* [getLocalColumns](#getLocalColumns)() :  Gets the local columns names of the foreign relation...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$className`
* `array` `$targetColumns`
* `array` `$localColumns`
* `?string` `$name = null`

<hr>

#### `getName()`
  Gets the foreign key name.

##### Return type : `string`

<hr>

#### `getClassName()`
  Gets the bound PdoRowInterface implementor class name.

##### Return type : `string`

<hr>

#### `getTargetColumns()`
  Gets a list of target column names.

##### Return type : `array`

<hr>

#### `getLocalColumns()`
  Gets the local columns names of the foreign relation.

##### Return type : `array`

<hr>


