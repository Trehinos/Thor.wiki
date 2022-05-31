# Style `final class`

**Namespace** : `Thor\Tools\Spreadsheet\Style`

## Static methods

* [color](#color)()1
* [setColor](#setColor)()1
* [createStyle](#createStyle)()1

## Public methods

* [__construct](#__construct)()1
* [color](#color)()1
* [setColor](#setColor)()1
* [apply](#apply)()1
* [createStyle](#createStyle)()1

## Static methods

### `color()`
#### Parameters

* `string $name`

#### Return type : `PhpOffice\PhpSpreadsheet\Style\Color`

### `setColor()`
#### Parameters

* `string $name`
* `PhpOffice\PhpSpreadsheet\Style\Color $color`

#### Return type : `void`

### `createStyle()`
#### Parameters

* `string $fontName = "Calibri"`
* `int $size = 10`
* `?PhpOffice\PhpSpreadsheet\Style\Color $fontColor = null`
* `string $fillType = "solid"`
* `?PhpOffice\PhpSpreadsheet\Style\Color $fillStartColor = null`
* `?PhpOffice\PhpSpreadsheet\Style\Color $fillEndColor = null`
* `?PhpOffice\PhpSpreadsheet\Style\Border $borderTop = null`
* `?PhpOffice\PhpSpreadsheet\Style\Border $borderRight = null`
* `?PhpOffice\PhpSpreadsheet\Style\Border $borderBottom = null`
* `?PhpOffice\PhpSpreadsheet\Style\Border $borderLeft = null`

#### Return type : `self`


## Public methods

### `__construct()`
#### Parameters

* `?PhpOffice\PhpSpreadsheet\Style\Font $font = null`
* `?PhpOffice\PhpSpreadsheet\Style\Fill $fill = null`
* `?PhpOffice\PhpSpreadsheet\Style\Borders $borders = null`

#### Return type : ``

### `color()`
#### Parameters

* `string $name`

#### Return type : `PhpOffice\PhpSpreadsheet\Style\Color`

### `setColor()`
#### Parameters

* `string $name`
* `PhpOffice\PhpSpreadsheet\Style\Color $color`

#### Return type : `void`

### `apply()`
#### Parameters

* `PhpOffice\PhpSpreadsheet\Cell\Cell $cell`

#### Return type : `void`

### `createStyle()`
#### Parameters

* `string $fontName = "Calibri"`
* `int $size = 10`
* `?PhpOffice\PhpSpreadsheet\Style\Color $fontColor = null`
* `string $fillType = "solid"`
* `?PhpOffice\PhpSpreadsheet\Style\Color $fillStartColor = null`
* `?PhpOffice\PhpSpreadsheet\Style\Color $fillEndColor = null`
* `?PhpOffice\PhpSpreadsheet\Style\Border $borderTop = null`
* `?PhpOffice\PhpSpreadsheet\Style\Border $borderRight = null`
* `?PhpOffice\PhpSpreadsheet\Style\Border $borderBottom = null`
* `?PhpOffice\PhpSpreadsheet\Style\Border $borderLeft = null`

#### Return type : `self`


## Public properties

### `font:?PhpOffice\PhpSpreadsheet\Style\Font`
### `fill:?PhpOffice\PhpSpreadsheet\Style\Fill`
### `borders:?PhpOffice\PhpSpreadsheet\Style\Borders`

