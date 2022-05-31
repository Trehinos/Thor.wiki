# Console `class`

**Namesepace** : `Thor\Cli\Console\Console`

A class to control Cli output.

## Public methods

### function __construct : 
Constructs a new Console with default mode.

### function mode : self
Changes Foreground and Background colors.

#### Parameters

* Thor\Cli\Console\Mode $mode = (not string)

### function __destruct : 
Reset the cursor

### function color : self
Change Foreground color.

#### Parameters

* Thor\Cli\Console\Color $color = (not string)
* ?Thor\Cli\Console\Mode $mode = null

### function fColor : self
Change Foreground color.

#### Parameters

* Thor\Cli\Console\Color $fc = (not string)
* ?Thor\Cli\Console\Mode $mode = null

### function bColor : self
Change Background color.

#### Parameters

* Thor\Cli\Console\Color $bc = (not string)
* ?Thor\Cli\Console\Mode $mode = null

### function clear : self
Clear the screen

### function write : self
Print a text on the screen.

#### Parameters

* string $text

### function writeFix : self
Print a text on the screen.

#### Parameters

* string $text
* int $minSize
* int $direction = 1

### function writeInline : self
Print a text on the screen. And locate the cursor at the beginning of the same line.

#### Parameters

* string $text

### function writeln : self
Print a text on the screen. Then, print a new line.

#### Parameters

* string $text = ""

### function echoes : self
Write all the texts with specified modes/colors.

#### Parameters

* Thor\Cli\Console\Color|Thor\Cli\Console\Mode|Thor\Cli\Console\CursorControl|Stringable|string $elements = ""


