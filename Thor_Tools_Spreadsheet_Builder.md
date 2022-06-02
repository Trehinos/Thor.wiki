# Builder `final class`

> **FQN** : `Thor\Tools\Spreadsheet\Builder`  

## Summary

### Public properties

* $type `:Thor\Tools\Spreadsheet\FileType`
* $styles `:Thor\Tools\Spreadsheet\StyleCollection`

### Static methods

* [read](#read)()

### Public methods

* [__construct](#__construct)()
* [spreadsheet](#spreadsheet)()
* [cell](#cell)()
* [write](#write)()

## Details

### Static methods

#### `read()`
##### Parameters

* `string` `$filename`
* [FileType](Thor_Tools_Spreadsheet_FileType) `$type`

##### Return type : `self`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [Spreadsheet](PhpOffice_PhpSpreadsheet_Spreadsheet) `$spreadsheet = null`
* [FileType](Thor_Tools_Spreadsheet_FileType) `$type = (...)`
* [StyleCollection](Thor_Tools_Spreadsheet_StyleCollection) `$styles = (...)`

<hr>

#### `spreadsheet()`
##### Return type : [Spreadsheet](PhpOffice_PhpSpreadsheet_Spreadsheet)

<hr>

#### `cell()`
##### Parameters

* `mixed` `$value`
* `string` `$coordinates`
* `?int` `$sheetIndex = null`
* `?string` `$style = null`

##### Return type : `self`

<hr>

#### `write()`
##### Parameters

* `string` `$filename`

<hr>


