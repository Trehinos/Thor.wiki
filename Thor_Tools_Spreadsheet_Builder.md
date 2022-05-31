# Builder `final class`

**Namesepace** : `Thor\Tools\Spreadsheet\Builder`



## Static methods

### function read : self


#### Parameters

* string $filename
* Thor\Tools\Spreadsheet\FileType $type


## Public methods

### function __construct : 


#### Parameters

* ?PhpOffice\PhpSpreadsheet\Spreadsheet $spreadsheet = null
* Thor\Tools\Spreadsheet\FileType $type = (not string)
* Thor\Tools\Spreadsheet\StyleCollection $styles = (not string)

### function spreadsheet : PhpOffice\PhpSpreadsheet\Spreadsheet


### function cell : self


#### Parameters

* mixed $value
* string $coordinates
* ?int $sheetIndex = null
* ?string $style = null

### function write : void


#### Parameters

* string $filename

### function read : self


#### Parameters

* string $filename
* Thor\Tools\Spreadsheet\FileType $type


## Public properties

### type:Thor\Tools\Spreadsheet\FileType
### styles:Thor\Tools\Spreadsheet\StyleCollection

