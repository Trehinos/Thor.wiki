# Console `class`

**Namesepace** : `Thor\Cli\Console\Console`

A class to control Cli output.

## Public methods

* [__construct](#__construct)() : Constructs a new Console with default mode.

* [mode](#mode)() : Changes Foreground and Background colors.

* [__destruct](#__destruct)() : Reset the cursor

* [color](#color)() : Change Foreground color.

* [fColor](#fColor)() : Change Foreground color.

* [bColor](#bColor)() : Change Background color.

* [clear](#clear)() : Clear the screen

* [write](#write)() : Print a text on the screen.

* [writeFix](#writeFix)() : Print a text on the screen.

* [writeInline](#writeInline)() : Print a text on the screen. And locate the cursor at the beginning of the same line.

* [writeln](#writeln)() : Print a text on the screen. Then, print a new line.

* [echoes](#echoes)() : Write all the texts with specified modes/colors.


## Public methods

### `__construct()`
Constructs a new Console with default mode.

#### Return type : ``

### `mode()`
Changes Foreground and Background colors.

#### Parameters

* `Thor\Cli\Console\Mode $mode = (...)`

#### Return type : `self`

### `__destruct()`
Reset the cursor

#### Return type : ``

### `color()`
Change Foreground color.

#### Parameters

* `Thor\Cli\Console\Color $color = (...)`
* `?Thor\Cli\Console\Mode $mode = null`

#### Return type : `self`

### `fColor()`
Change Foreground color.

#### Parameters

* `Thor\Cli\Console\Color $fc = (...)`
* `?Thor\Cli\Console\Mode $mode = null`

#### Return type : `self`

### `bColor()`
Change Background color.

#### Parameters

* `Thor\Cli\Console\Color $bc = (...)`
* `?Thor\Cli\Console\Mode $mode = null`

#### Return type : `self`

### `clear()`
Clear the screen

#### Return type : `self`

### `write()`
Print a text on the screen.

#### Parameters

* `string $text`

#### Return type : `self`

### `writeFix()`
Print a text on the screen.

#### Parameters

* `string $text`
* `int $minSize`
* `int $direction = 1`

#### Return type : `self`

### `writeInline()`
Print a text on the screen. And locate the cursor at the beginning of the same line.

#### Parameters

* `string $text`

#### Return type : `self`

### `writeln()`
Print a text on the screen. Then, print a new line.

#### Parameters

* `string $text = ""`

#### Return type : `self`

### `echoes()`
Write all the texts with specified modes/colors.

#### Parameters

* `Thor\Cli\Console\Color|Thor\Cli\Console\Mode|Thor\Cli\Console\CursorControl|Stringable|string $elements = ""`

#### Return type : `self`


