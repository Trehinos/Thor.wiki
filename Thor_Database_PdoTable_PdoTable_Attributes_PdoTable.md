# PdoTable `class`

**Namespace** : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

Describe a PdoTable attribute. Use this attribute 
## Public methods

* [__construct](#__construct)()
* [getTableName](#getTableName)() : Returns the SQL table name.
* [getPrimaryKeys](#getPrimaryKeys)() : Returns the primary keys of the class.
* [getAutoColumnName](#getAutoColumnName)() : Returns the auto-increment column name. Can be nul

## Public methods

### `__construct()`
#### Parameters

* `?string $tableName = null`
* `array $primary = []`
* `?string $auto = null`

### `getTableName()`
Returns the SQL table name.

#### Return type : `?string`

### `getPrimaryKeys()`
Returns the primary keys of the class.

#### Return type : `array`

### `getAutoColumnName()`
Returns the auto-increment column name. Can be null if none is defined.

#### Return type : `?string`


