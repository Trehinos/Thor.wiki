# PdoIndex `class`

> **FQN** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex`  

  Represents an table index.

## Attributes

* `#[Attribute(73)]`
## Summary

### Public methods

* [__construct](#__construct)()
* [getName](#getName)() :  Gets the index's name...
* [getColumnNames](#getColumnNames)() :  Gets the column names of this index...
* [isUnique](#isUnique)() :  Returns true if the index is an unique index...
* [getSql](#getSql)() :  Gets the constraint's SQL...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `array` `$columnNames`
* `bool` `$isUnique = false`
* `?string` `$name = null`

<hr>

#### `getName()`
  Gets the index's name.

##### Return type : `string`

<hr>

#### `getColumnNames()`
  Gets the column names of this index.

##### Return type : `array`

<hr>

#### `isUnique()`
  Returns true if the index is an unique index.

##### Return type : `bool`

<hr>

#### `getSql()`
  Gets the constraint's SQL.

##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>


