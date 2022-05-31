# Strings `final class`

**Namesepace** : `Thor\Tools\Strings`

Provides static methods to operate on strings.

## Static methods

### function split()
Split a first element (head) and the rest of the string (tail) against a specified delimiter.

#### Parameters

* string $stringToSplit
* string $delimiter
* string $head

#### Return type

string### function interpolate()


#### Parameters

* string $string
* array $context = []
* Thor\Tools\PlaceholderFormat $placeholder = (not string)

#### Return type

string### function prefix()
- If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
- otherwise : returns `''`.

#### Parameters

* string $prefix
* ?string $str

#### Return type

string### function suffix()
- If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
- otherwise : returns `''`.

#### Parameters

* ?string $str
* string $suffix

#### Return type

string
## Public methods

### function split()
Split a first element (head) and the rest of the string (tail) against a specified delimiter.

#### Parameters

* string $stringToSplit
* string $delimiter
* string $head

#### Return type

string### function interpolate()


#### Parameters

* string $string
* array $context = []
* Thor\Tools\PlaceholderFormat $placeholder = (not string)

#### Return type

string### function prefix()
- If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
- otherwise : returns `''`.

#### Parameters

* string $prefix
* ?string $str

#### Return type

string### function suffix()
- If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
- otherwise : returns `''`.

#### Parameters

* ?string $str
* string $suffix

#### Return type

string
