# Console `class`

> **FQN** : `Thor\Cli\Console\Console`  

  A class to control Cli output.

## Summary

### Class constants

* `COLOR_START` = '['
* `COLOR_END` = 'm'
* `CLEAR` = '[H[J'

### Public methods

* [__construct](#__construct)() :  Constructs a new Console with default mode...
* [mode](#mode)() :  Changes Foreground and Background colors...
* [__destruct](#__destruct)() :  Reset the cursor ...
* [color](#color)() :  Change Foreground color...
* [fColor](#fColor)() :  Change Foreground color...
* [bColor](#bColor)() :  Change Background color...
* [clear](#clear)() :  Clear the screen ...
* [write](#write)() :  Print a text on the screen...
* [writeFix](#writeFix)() :  Print a text on the screen...
* [writeInline](#writeInline)() :  Print a text on the screen...
* [writeln](#writeln)() :  Print a text on the screen...
* [echoes](#echoes)() :  Write all the texts with specified modes/colors...

## Details

### Public methods

#### `__construct()`
  Constructs a new Console with default mode.

<hr>

#### `mode()`
  Changes Foreground and Background colors.

##### Parameters

* [Mode](Thor_Cli_Console_Mode) `$mode = (...)`

##### Return type : `self`

<hr>

#### `__destruct()`
  Reset the cursor

<hr>

#### `color()`
  Change Foreground color.

##### Parameters

* [Color](Thor_Cli_Console_Color) `$color = (...)`
* [Mode](Thor_Cli_Console_Mode) `$mode = null`

##### Return type : `self`

<hr>

#### `fColor()`
  Change Foreground color.

##### Parameters

* [Color](Thor_Cli_Console_Color) `$fc = (...)`
* [Mode](Thor_Cli_Console_Mode) `$mode = null`

##### Return type : `self`

<hr>

#### `bColor()`
  Change Background color.

##### Parameters

* [Color](Thor_Cli_Console_Color) `$bc = (...)`
* [Mode](Thor_Cli_Console_Mode) `$mode = null`

##### Return type : `self`

<hr>

#### `clear()`
  Clear the screen

##### Return type : `self`

<hr>

#### `write()`
  Print a text on the screen.

##### Parameters

* `string` `$text`

##### Return type : `self`

<hr>

#### `writeFix()`
  Print a text on the screen.

##### Parameters

* `string` `$text`
* `int` `$minSize`
* `int` `$direction = 1`

##### Return type : `self`

<hr>

#### `writeInline()`
  Print a text on the screen. And locate the cursor at the beginning of the same line.

##### Parameters

* `string` `$text`

##### Return type : `self`

<hr>

#### `writeln()`
  Print a text on the screen. Then, print a new line.

##### Parameters

* `string` `$text = ""`

##### Return type : `self`

<hr>

#### `echoes()`
  Write all the texts with specified modes/colors.

##### Parameters

* [Color](Thor_Cli_Console_Color)|[Mode](Thor_Cli_Console_Mode)|[CursorControl](Thor_Cli_Console_CursorControl)|`Stringable`|`string` `$elements = ""`

##### Return type : `self`

<hr>


