# Console `class`

**Namesepace** : `Thor\Cli\Console\Console`

A class to control Cli output.

## Public methods

### function __construct()
Constructs a new Console with default mode.

#### Return type

### function mode()
Changes Foreground and Background colors.

#### Parameters

* Thor\Cli\Console\Mode $mode = (not string)

#### Return type

self### function __destruct()
Reset the cursor

#### Return type

### function color()
Change Foreground color.

#### Parameters

* Thor\Cli\Console\Color $color = (not string)
* ?Thor\Cli\Console\Mode $mode = null

#### Return type

self### function fColor()
Change Foreground color.

#### Parameters

* Thor\Cli\Console\Color $fc = (not string)
* ?Thor\Cli\Console\Mode $mode = null

#### Return type

self### function bColor()
Change Background color.

#### Parameters

* Thor\Cli\Console\Color $bc = (not string)
* ?Thor\Cli\Console\Mode $mode = null

#### Return type

self### function clear()
Clear the screen

#### Return type

self### function write()
Print a text on the screen.

#### Parameters

* string $text

#### Return type

self### function writeFix()
Print a text on the screen.

#### Parameters

* string $text
* int $minSize
* int $direction = 1

#### Return type

self### function writeInline()
Print a text on the screen. And locate the cursor at the beginning of the same line.

#### Parameters

* string $text

#### Return type

self### function writeln()
Print a text on the screen. Then, print a new line.

#### Parameters

* string $text = ""

#### Return type

self### function echoes()
Write all the texts with specified modes/colors.

#### Parameters

* Thor\Cli\Console\Color|Thor\Cli\Console\Mode|Thor\Cli\Console\CursorControl|Stringable|string $elements = ""

#### Return type

self
