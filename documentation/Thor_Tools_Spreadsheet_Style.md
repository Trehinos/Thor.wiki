# Style `final class`

**Namesepace** : `Thor\Tools\Spreadsheet\Style`



## Static methods

### function color : PhpOffice\PhpSpreadsheet\Style\Color


#### Parameters

* string $name

### function setColor : void


#### Parameters

* string $name
* PhpOffice\PhpSpreadsheet\Style\Color $color

### function createStyle : self


#### Parameters

* string $fontName = "Calibri"
* int $size = 10
* ?PhpOffice\PhpSpreadsheet\Style\Color $fontColor = null
* string $fillType = "solid"
* ?PhpOffice\PhpSpreadsheet\Style\Color $fillStartColor = null
* ?PhpOffice\PhpSpreadsheet\Style\Color $fillEndColor = null
* ?PhpOffice\PhpSpreadsheet\Style\Border $borderTop = null
* ?PhpOffice\PhpSpreadsheet\Style\Border $borderRight = null
* ?PhpOffice\PhpSpreadsheet\Style\Border $borderBottom = null
* ?PhpOffice\PhpSpreadsheet\Style\Border $borderLeft = null


## Public methods

### function __construct : 


#### Parameters

* ?PhpOffice\PhpSpreadsheet\Style\Font $font = null
* ?PhpOffice\PhpSpreadsheet\Style\Fill $fill = null
* ?PhpOffice\PhpSpreadsheet\Style\Borders $borders = null

### function color : PhpOffice\PhpSpreadsheet\Style\Color


#### Parameters

* string $name

### function setColor : void


#### Parameters

* string $name
* PhpOffice\PhpSpreadsheet\Style\Color $color

### function apply : void


#### Parameters

* PhpOffice\PhpSpreadsheet\Cell\Cell $cell

### function createStyle : self


#### Parameters

* string $fontName = "Calibri"
* int $size = 10
* ?PhpOffice\PhpSpreadsheet\Style\Color $fontColor = null
* string $fillType = "solid"
* ?PhpOffice\PhpSpreadsheet\Style\Color $fillStartColor = null
* ?PhpOffice\PhpSpreadsheet\Style\Color $fillEndColor = null
* ?PhpOffice\PhpSpreadsheet\Style\Border $borderTop = null
* ?PhpOffice\PhpSpreadsheet\Style\Border $borderRight = null
* ?PhpOffice\PhpSpreadsheet\Style\Border $borderBottom = null
* ?PhpOffice\PhpSpreadsheet\Style\Border $borderLeft = null


## Public properties

### font:?PhpOffice\PhpSpreadsheet\Style\Font
### fill:?PhpOffice\PhpSpreadsheet\Style\Fill
### borders:?PhpOffice\PhpSpreadsheet\Style\Borders

