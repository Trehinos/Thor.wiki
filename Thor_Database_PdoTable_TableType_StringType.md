# StringType `class`

> **FQN** : `Thor\Database\PdoTable\TableType\StringType`  
> **Extends** : [BaseType](Thor_Database_PdoTable_TableType_BaseType)  
> **Implements** : [TableTypeInterface](Thor_Database_PdoTable_TableType_TableTypeInterface)  

## Summary

### Public properties

* $size `:int`

### Public methods

* [__construct](#__construct)()
* [toPhpValue](#toPhpValue)()
* [toSqlValue](#toSqlValue)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* `int` `$size = 255`
* `string` `$sqlType = "VARCHAR"`

<hr>

#### `toPhpValue()`
##### Parameters

* `mixed` `$sqlValue`

##### Return type : `string`

<hr>

#### `toSqlValue()`
##### Parameters

* `mixed` `$phpValue`

##### Return type : `string`

<hr>


