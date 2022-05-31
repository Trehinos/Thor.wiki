# Builder `final class`

**Namesepace** : `Thor\Tools\Spreadsheet\Builder`



## Static methods

### function read()


#### Parameters

* string $filename
* Thor\Tools\Spreadsheet\FileType $type

#### Return type

self
## Public methods

### function __construct()


#### Parameters

* ?PhpOffice\PhpSpreadsheet\Spreadsheet $spreadsheet = null
* Thor\Tools\Spreadsheet\FileType $type = (not string)
* Thor\Tools\Spreadsheet\StyleCollection $styles = (not string)

#### Return type

### function spreadsheet()


#### Return type

PhpOffice\PhpSpreadsheet\Spreadsheet### function cell()


#### Parameters

* mixed $value
* string $coordinates
* ?int $sheetIndex = null
* ?string $style = null

#### Return type

self### function write()


#### Parameters

* string $filename

#### Return type

void### function read()


#### Parameters

* string $filename
* Thor\Tools\Spreadsheet\FileType $type

#### Return type

self
## Public properties

### type:Thor\Tools\Spreadsheet\FileType
### styles:Thor\Tools\Spreadsheet\StyleCollection

