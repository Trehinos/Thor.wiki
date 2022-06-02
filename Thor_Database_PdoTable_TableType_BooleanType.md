# BooleanType `class`

> **FQN** : `Thor\Database\PdoTable\TableType\BooleanType`  
> **Extends** : [BaseType](Thor_Database_PdoTable_TableType_BaseType)  
> **Implements** : [TableTypeInterface](Thor_Database_PdoTable_TableType_TableTypeInterface)  

## Summary

### Public methods

* [__construct](#__construct)()
* [toPhpValue](#toPhpValue)()
* [toSqlValue](#toSqlValue)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$sqlType = "INTEGER(1)"`
* `string` `$sqlTrue = "1"`
* `string` `$sqlFalse = "0"`

<hr>

#### `toPhpValue()`
##### Parameters

* `mixed` `$sqlValue`

##### Return type : `bool`

<hr>

#### `toSqlValue()`
##### Parameters

* `mixed` `$phpValue`

##### Return type : `string`

<hr>


