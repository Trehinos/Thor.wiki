# Builder `final class`

**Namesepace** : `Thor\Tools\Spreadsheet\Builder`



## Static methods

* [read](#read)() : 


## Public methods

* [__construct](#__construct)() : 

* [spreadsheet](#spreadsheet)() : 

* [cell](#cell)() : 

* [write](#write)() : 

* [read](#read)() : 


## Static methods

### `read()`


#### Parameters

* `string $filename`
* `Thor\Tools\Spreadsheet\FileType $type`

#### Return type : `self`


## Public methods

### `__construct()`


#### Parameters

* `?PhpOffice\PhpSpreadsheet\Spreadsheet $spreadsheet = null`
* `Thor\Tools\Spreadsheet\FileType $type = (...)`
* `Thor\Tools\Spreadsheet\StyleCollection $styles = (...)`

#### Return type : ``

### `spreadsheet()`


#### Return type : `PhpOffice\PhpSpreadsheet\Spreadsheet`

### `cell()`


#### Parameters

* `mixed $value`
* `string $coordinates`
* `?int $sheetIndex = null`
* `?string $style = null`

#### Return type : `self`

### `write()`


#### Parameters

* `string $filename`

#### Return type : `void`

### `read()`


#### Parameters

* `string $filename`
* `Thor\Tools\Spreadsheet\FileType $type`

#### Return type : `self`


## Public properties

### `type:Thor\Tools\Spreadsheet\FileType`
### `styles:Thor\Tools\Spreadsheet\StyleCollection`

