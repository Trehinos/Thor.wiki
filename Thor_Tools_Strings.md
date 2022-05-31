# Strings `final class`

**Namesepace** : `Thor\Tools\Strings`

Provides static methods to operate on strings.

## Static methods

* [split](#split)() : Split a first element (head) and the rest of the string (tail) against a specified delimiter.

* [interpolate](#interpolate)() : 

* [prefix](#prefix)() : - If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
- otherwise : returns `''`.

* [suffix](#suffix)() : - If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
- otherwise : returns `''`.


## Public methods

* [split](#split)() : Split a first element (head) and the rest of the string (tail) against a specified delimiter.

* [interpolate](#interpolate)() : 

* [prefix](#prefix)() : - If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
- otherwise : returns `''`.

* [suffix](#suffix)() : - If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
- otherwise : returns `''`.


## Static methods

### `split()`
Split a first element (head) and the rest of the string (tail) against a specified delimiter.

#### Parameters

* `string $stringToSplit`
* `string $delimiter`
* `string $head`

#### Return type : `string`

### `interpolate()`


#### Parameters

* `string $string`
* `array $context = []`
* `Thor\Tools\PlaceholderFormat $placeholder = (...)`

#### Return type : `string`

### `prefix()`
- If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
- otherwise : returns `''`.

#### Parameters

* `string $prefix`
* `?string $str`

#### Return type : `string`

### `suffix()`
- If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
- otherwise : returns `''`.

#### Parameters

* `?string $str`
* `string $suffix`

#### Return type : `string`


## Public methods

### `split()`
Split a first element (head) and the rest of the string (tail) against a specified delimiter.

#### Parameters

* `string $stringToSplit`
* `string $delimiter`
* `string $head`

#### Return type : `string`

### `interpolate()`


#### Parameters

* `string $string`
* `array $context = []`
* `Thor\Tools\PlaceholderFormat $placeholder = (...)`

#### Return type : `string`

### `prefix()`
- If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
- otherwise : returns `''`.

#### Parameters

* `string $prefix`
* `?string $str`

#### Return type : `string`

### `suffix()`
- If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
- otherwise : returns `''`.

#### Parameters

* `?string $str`
* `string $suffix`

#### Return type : `string`


