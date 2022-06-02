# DataTables `final class`

> **FQN** : `Thor\Tools\DataTables`  

  Bridge for DataTables and PdoTable.

## Summary

### Public methods

* [__construct](#__construct)()
* [process](#process)()
* [getDatabase](#getDatabase)()
* [getColumns](#getColumns)()
* [getDataTable](#getDataTable)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$className`
* [PdoHandler](Thor_Database_PdoExtension_PdoHandler) `$handler`
* `array` `$columns = []`
* `array` `$formatters = []`

<hr>

#### `process()`
##### Parameters

* `array` `$toProcess`

##### Return type : `string`

<hr>

#### `getDatabase()`
##### Return type : [Database](DataTables_Database)

<hr>

#### `getColumns()`
##### Return type : `array`

<hr>

#### `getDataTable()`
##### Parameters

* `array` `$labels = []`

##### Attributes

* `#[ArrayShape({"table":"Thor\\Web\\Node","data":"string"})]`
##### Return type : `array`

<hr>


