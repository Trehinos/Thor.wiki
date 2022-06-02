# PdoTable `class`

> **FQN** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`  

  Describe a PdoTable attribute. Use this attribute on a PdoRowInterface implementor  to specify the corresponding table name, primary keys and auto-increment.

## Attributes

* `#[Attribute(1)]`
## Summary

### Public methods

* [__construct](#__construct)()
* [getTableName](#getTableName)() :  Returns the SQL table name...
* [getPrimaryKeys](#getPrimaryKeys)() :  Returns the primary keys of the class...
* [getAutoColumnName](#getAutoColumnName)() :  Returns the auto-increment column name...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `?string` `$tableName = null`
* `array` `$primary = []`
* `?string` `$auto = null`

<hr>

#### `getTableName()`
  Returns the SQL table name.

##### Return type : `?string`

<hr>

#### `getPrimaryKeys()`
  Returns the primary keys of the class.

##### Return type : `array`

<hr>

#### `getAutoColumnName()`
  Returns the auto-increment column name. Can be null if none is defined.

##### Return type : `?string`

<hr>


