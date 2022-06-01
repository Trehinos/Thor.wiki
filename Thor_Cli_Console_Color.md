# Color `enum`

> **FQN** : `Thor\Cli\Console\Color`  
> **Implements** : [UnitEnum](UnitEnum), [BackedEnum](BackedEnum)  

## Cases

* `BLACK` = 0
* `RED` = 1
* `GREEN` = 2
* `YELLOW` = 3
* `BLUE` = 4
* `MAGENTA` = 5
* `CYAN` = 6
* `GRAY` = 7
* `FG_BLACK` = 30
* `FG_RED` = 31
* `FG_GREEN` = 32
* `FG_YELLOW` = 33
* `FG_BLUE` = 34
* `FG_MAGENTA` = 35
* `FG_CYAN` = 36
* `FG_GRAY` = 37
* `BG_BLACK` = 40
* `BG_RED` = 41
* `BG_GREEN` = 42
* `BG_YELLOW` = 43
* `BG_BLUE` = 44
* `BG_MAGENTA` = 45
* `BG_CYAN` = 46
* `BG_GRAY` = 47
## Public properties

* $name `:string`
* $value `:int`

## Static methods

* [cases](#cases)()
* [from](#from)()
* [tryFrom](#tryFrom)()

## Public methods

* [fg](#fg)()
* [bg](#bg)()

## Static methods

### `cases()`
#### Return type : `array`

<hr>

### `from()`
#### Parameters

* `string`|`int` `$value`

#### Return type : `static`

<hr>

### `tryFrom()`
#### Parameters

* `string`|`int` `$value`

#### Return type : `?static`

<hr>


## Public methods

### `fg()`
#### Return type : `int`

<hr>

### `bg()`
#### Return type : `int`

<hr>


