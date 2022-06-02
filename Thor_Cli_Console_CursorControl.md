# CursorControl `class`

> **FQN** : `Thor\Cli\Console\CursorControl`  

## Summary

### Class constants

* `HOME` = '[0K'
* `UP` = '[yA'
* `DOWN` = '[yB'
* `RIGHT` = '[xC'
* `LEFT` = '[xD'
* `POS` = '[y;xf'
* `SAVE` = '[s'
* `UNSAVE` = '[u'
* `SAVEALL` = '7'
* `RESTORE` = '8'

### Static methods

* [moveUp](#moveUp)() :  Moves the cursor up...
* [moveDown](#moveDown)() :  Moves the cursor down...
* [moveLeft](#moveLeft)() :  Moves the cursor left...
* [moveRight](#moveRight)() :  Moves the cursors right...
* [locate](#locate)() :  Locate the cursor at the specified row ($y) and column ($x)...
* [home](#home)() :  Locate the cursor at the specified row ($y) and column ($x)...

### Public methods

* [resolves](#resolves)()

## Details

### Static methods

#### `moveUp()`
  Moves the cursor up.

##### Parameters

* `int` `$y`

##### Return type : `self`

<hr>

#### `moveDown()`
  Moves the cursor down.

##### Parameters

* `int` `$y`

##### Return type : `self`

<hr>

#### `moveLeft()`
  Moves the cursor left.

##### Parameters

* `int` `$x`

##### Return type : `self`

<hr>

#### `moveRight()`
  Moves the cursors right.

##### Parameters

* `int` `$x`

##### Return type : `self`

<hr>

#### `locate()`
  Locate the cursor at the specified row ($y) and column ($x).

##### Parameters

* `int` `$y`
* `int` `$x`

##### Return type : `self`

<hr>

#### `home()`
  Locate the cursor at the specified row ($y) and column ($x).

##### Return type : `self`

<hr>


### Public methods

#### `resolves()`
<hr>


