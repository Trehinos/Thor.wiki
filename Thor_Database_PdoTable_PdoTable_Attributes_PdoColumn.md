# PdoColumn `class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn`

Describe a PdoColumn attribute. Use this attribute on a PdoRowInterface implementor
to specify a column from which read and which to write data in the database.

## Public methods

* [__construct](#__construct)() : 

* [toPhp](#toPhp)() : Transforms the $sqlValue to a PHP value with this object callable.

* [toSql](#toSql)() : Transforms the $phpValue to an SQL value with this object callable.

* [getPhpType](#getPhpType)() : Gets the defined PHP type.

* [isNullable](#isNullable)() : Returns true if this column is nullable.

* [getDefault](#getDefault)() : The default value of this column.

* [getName](#getName)() : Gets the name of the SQL column.

* [getSqlType](#getSqlType)() : Gets the defined SQL type.


## Public methods

### `__construct()`


#### Parameters

* `string $name`
* `Thor\Database\PdoTable\TableType\TableTypeInterface $type`
* `bool $nullable = true`
* `mixed $defaultValue = null`

#### Return type : ``

### `toPhp()`
Transforms the $sqlValue to a PHP value with this object callable.

#### Parameters

* `mixed $sqlValue`

#### Return type : `mixed`

### `toSql()`
Transforms the $phpValue to an SQL value with this object callable.

#### Parameters

* `mixed $phpValue`

#### Return type : `mixed`

### `getPhpType()`
Gets the defined PHP type.

#### Return type : `string`

### `isNullable()`
Returns true if this column is nullable.

#### Return type : `bool`

### `getDefault()`
The default value of this column.

#### Return type : `mixed`

### `getName()`
Gets the name of the SQL column.

#### Return type : `string`

### `getSqlType()`
Gets the defined SQL type.

#### Return type : `string`


