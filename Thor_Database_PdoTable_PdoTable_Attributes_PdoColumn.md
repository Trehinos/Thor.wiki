# PdoColumn `class`

> **FQN** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn`  

  Describe a PdoColumn attribute. Use this attribute on a PdoRowInterface implementor  to specify a column from which read and which to write data in the database.

## Attributes

* `#[Attribute(73)]`
## Summary

### Public methods

* [__construct](#__construct)()
* [toPhp](#toPhp)() :  Transforms the $sqlValue to a PHP value with this object callable...
* [toSql](#toSql)() :  Transforms the $phpValue to an SQL value with this object callable...
* [getPhpType](#getPhpType)() :  Gets the defined PHP type...
* [isNullable](#isNullable)() :  Returns true if this column is nullable...
* [getDefault](#getDefault)() :  The default value of this column...
* [getName](#getName)() :  Gets the name of the SQL column...
* [getSqlType](#getSqlType)() :  Gets the defined SQL type...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$name`
* [TableTypeInterface](Thor_Database_PdoTable_TableType_TableTypeInterface) `$type`
* `bool` `$nullable = true`
* `mixed` `$defaultValue = null`

<hr>

#### `toPhp()`
  Transforms the $sqlValue to a PHP value with this object callable.

##### Parameters

* `mixed` `$sqlValue`

##### Return type : `mixed`

<hr>

#### `toSql()`
  Transforms the $phpValue to an SQL value with this object callable.

##### Parameters

* `mixed` `$phpValue`

##### Return type : `mixed`

<hr>

#### `getPhpType()`
  Gets the defined PHP type.

##### Return type : `string`

<hr>

#### `isNullable()`
  Returns true if this column is nullable.

##### Return type : `bool`

<hr>

#### `getDefault()`
  The default value of this column.

##### Return type : `mixed`

<hr>

#### `getName()`
  Gets the name of the SQL column.

##### Return type : `string`

<hr>

#### `getSqlType()`
  Gets the defined SQL type.

##### Return type : `string`

<hr>


