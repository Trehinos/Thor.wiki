# Strings `final class`

**Namesepace** : `Thor\Tools\Strings`

Provides static methods to operate on strings.

## Static methods

### function split : string
Split a first element (head) and the rest of the string (tail) against a specified delimiter.

#### Parameters

* string $stringToSplit
* string $delimiter
* string $head

### function interpolate : string


#### Parameters

* string $string
* array $context = []
* Thor\Tools\PlaceholderFormat $placeholder = (not string)

### function prefix : string
- If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
- otherwise : returns `''`.

#### Parameters

* string $prefix
* ?string $str

### function suffix : string
- If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
- otherwise : returns `''`.

#### Parameters

* ?string $str
* string $suffix


## Public methods

### function split : string
Split a first element (head) and the rest of the string (tail) against a specified delimiter.

#### Parameters

* string $stringToSplit
* string $delimiter
* string $head

### function interpolate : string


#### Parameters

* string $string
* array $context = []
* Thor\Tools\PlaceholderFormat $placeholder = (not string)

### function prefix : string
- If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
- otherwise : returns `''`.

#### Parameters

* string $prefix
* ?string $str

### function suffix : string
- If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
- otherwise : returns `''`.

#### Parameters

* ?string $str
* string $suffix


