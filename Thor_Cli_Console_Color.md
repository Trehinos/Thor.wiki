# Color `enum`

> **FQN** : `Thor\Cli\Console\Color`  
> **Implements** : `UnitEnum`, `BackedEnum`  

## Summary

### Cases

* `BLACK` = 0  
    `Color::FG_BLACK === Color::BLACK->fg()` && `Color::BG_BLACK === Color::BLACK->bg()`
* `RED` = 1  
    `Color::FG_RED === Color::RED->fg()` && `Color::BG_RED === Color::RED->bg()`
* `GREEN` = 2  
    `Color::FG_GREEN === Color::GREEN->fg()` && `Color::BG_GREEN === Color::GREEN->bg()`
* `YELLOW` = 3  
    `Color::FG_YELLOW === Color::YELLOW->fg()` && `Color::BG_YELLOW === Color::YELLOW->bg()`
* `BLUE` = 4  
    `Color::FG_BLUE === Color::BLUE->fg()` && `Color::BG_BLUE === Color::BLUE->bg()`
* `MAGENTA` = 5  
    `Color::FG_MAGENTA === Color::MAGENTA->fg()` && `Color::BG_MAGENTA === Color::MAGENTA->bg()`
* `CYAN` = 6  
    `Color::FG_CYAN === Color::CYAN->fg()` && `Color::BG_CYAN === Color::CYAN->bg()`
* `GRAY` = 7  
    `Color::FG_GRAY === Color::GRAY->fg()` && `Color::BG_GRAY === Color::GRAY->bg()`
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
  
### Public properties

* $name `:string`
* $value `:int`

### Static methods

* [cases](#cases)()
* [from](#from)()
* [tryFrom](#tryFrom)()

### Public methods

* [fg](#fg)()
* [bg](#bg)()

## Details

### Static methods

#### `cases()`
##### Return type : `array`

<hr>

#### `from()`
##### Parameters

* `string`|`int` `$value`

##### Return type : `static`

<hr>

#### `tryFrom()`
##### Parameters

* `string`|`int` `$value`

##### Return type : `?static`

<hr>


### Public methods

#### `fg()`
##### Return type : `int`

<hr>

#### `bg()`
##### Return type : `int`

<hr>


