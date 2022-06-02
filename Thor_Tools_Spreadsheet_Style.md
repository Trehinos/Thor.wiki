# Style `final class`

> **FQN** : `Thor\Tools\Spreadsheet\Style`  

## Summary

### Public properties

* $font `:?PhpOffice\PhpSpreadsheet\Style\Font`
* $fill `:?PhpOffice\PhpSpreadsheet\Style\Fill`
* $borders `:?PhpOffice\PhpSpreadsheet\Style\Borders`

### Static methods

* [color](#color)()
* [setColor](#setColor)()
* [createStyle](#createStyle)()

### Public methods

* [__construct](#__construct)()
* [apply](#apply)()

## Details

### Static methods

#### `color()`
##### Parameters

* `string` `$name`

##### Return type : [Color](PhpOffice_PhpSpreadsheet_Style_Color)

<hr>

#### `setColor()`
##### Parameters

* `string` `$name`
* [Color](PhpOffice_PhpSpreadsheet_Style_Color) `$color`

<hr>

#### `createStyle()`
##### Parameters

* `string` `$fontName = "Calibri"`
* `int` `$size = 10`
* [Color](PhpOffice_PhpSpreadsheet_Style_Color) `$fontColor = null`
* `string` `$fillType = "solid"`
* [Color](PhpOffice_PhpSpreadsheet_Style_Color) `$fillStartColor = null`
* [Color](PhpOffice_PhpSpreadsheet_Style_Color) `$fillEndColor = null`
* [Border](PhpOffice_PhpSpreadsheet_Style_Border) `$borderTop = null`
* [Border](PhpOffice_PhpSpreadsheet_Style_Border) `$borderRight = null`
* [Border](PhpOffice_PhpSpreadsheet_Style_Border) `$borderBottom = null`
* [Border](PhpOffice_PhpSpreadsheet_Style_Border) `$borderLeft = null`

##### Return type : `self`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [Font](PhpOffice_PhpSpreadsheet_Style_Font) `$font = null`
* [Fill](PhpOffice_PhpSpreadsheet_Style_Fill) `$fill = null`
* [Borders](PhpOffice_PhpSpreadsheet_Style_Borders) `$borders = null`

<hr>

#### `apply()`
##### Parameters

* [Cell](PhpOffice_PhpSpreadsheet_Cell_Cell) `$cell`

<hr>


