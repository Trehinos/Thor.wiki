# Style `final class`

**Namespace** : `Thor\Tools\Spreadsheet\Style`

## Static methods

* [color](#color)()
* [setColor](#setColor)()
* [createStyle](#createStyle)()

## Public methods

* [__construct](#__construct)()
* [color](#color)()
* [setColor](#setColor)()
* [apply](#apply)()
* [createStyle](#createStyle)()

## Static methods

### `color()`
#### Parameters

* `string $name`

#### Return type : `PhpOffice\PhpSpreadsheet\Style\Color`

<hr>

### `setColor()`
#### Parameters

* `string $name`
* `PhpOffice\PhpSpreadsheet\Style\Color $color`

<hr>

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

<hr>


## Public methods

### `__construct()`
#### Parameters

* `?PhpOffice\PhpSpreadsheet\Style\Font $font = null`
* `?PhpOffice\PhpSpreadsheet\Style\Fill $fill = null`
* `?PhpOffice\PhpSpreadsheet\Style\Borders $borders = null`

<hr>

### `color()`
#### Parameters

* `string $name`

#### Return type : `PhpOffice\PhpSpreadsheet\Style\Color`

<hr>

### `setColor()`
#### Parameters

* `string $name`
* `PhpOffice\PhpSpreadsheet\Style\Color $color`

<hr>

### `apply()`
#### Parameters

* `PhpOffice\PhpSpreadsheet\Cell\Cell $cell`

<hr>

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

<hr>


## Public properties

### `font:?PhpOffice\PhpSpreadsheet\Style\Font`
### `fill:?PhpOffice\PhpSpreadsheet\Style\Fill`
### `borders:?PhpOffice\PhpSpreadsheet\Style\Borders`

