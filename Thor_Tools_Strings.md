# Strings `final class`

> **FQN** : `Thor\Tools\Strings`  

  Provides static methods to operate on strings.

## Summary

### Static methods

* [split](#split)() :  Split a first element (head) and the rest of the string (tail) against a s...
* [interpolate](#interpolate)()
* [prefix](#prefix)() :   - If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,   - other...
* [suffix](#suffix)() :   - If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,   - other...

## Details

### Static methods

#### `split()`
  Split a first element (head) and the rest of the string (tail) against a specified delimiter.

##### Parameters

* `string` `$stringToSplit`
* `string` `$delimiter`
* `string` `$head`

##### Return type : `string`

<hr>

#### `interpolate()`
##### Parameters

* `string` `$string`
* `array` `$context = []`
* [PlaceholderFormat](Thor_Tools_PlaceholderFormat) `$placeholder = (...)`

##### Return type : `string`

<hr>

#### `prefix()`
   - If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,   - otherwise : returns `''`.

##### Parameters

* `string` `$prefix`
* `?string` `$str`

##### Return type : `string`

<hr>

#### `suffix()`
   - If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,   - otherwise : returns `''`.

##### Parameters

* `?string` `$str`
* `string` `$suffix`

##### Return type : `string`

<hr>


