# PlaceholderFormat `enum`

> **FQN** : `Thor\Tools\PlaceholderFormat`  
> **Implements** : `UnitEnum`  

  * `SIGIL` : "Your name is $name."  
 * `CURLY` : "Your name is {name}."  
 * `SHELL` : "Your name is ${name}."  
 * `BRACKETS` : "Your name is [=name]."  
 * `ESCAPE` : "Your name is \\(name)."

## Summary

### Cases

* `SIGIL`  
  
* `CURLY`  
  
* `SHELL`  
  
* `BRACKETS`  
  
* `ESCAPE`  
  
### Public properties

* $name `:string`

### Static methods

* [cases](#cases)()

### Public methods

* [format](#format)()
* [setReplace](#setReplace)()
* [matches](#matches)()

## Details

### Static methods

#### `cases()`
##### Return type : `array`

<hr>


### Public methods

#### `format()`
##### Parameters

* `string` `$key`

##### Return type : `string`

<hr>

#### `setReplace()`
##### Parameters

* `array` `$replaces`
* `string` `$key`
* `mixed` `$value`

<hr>

#### `matches()`
##### Parameters

* `string` `$key`
* `string` `$str`

##### Return type : `bool`

<hr>


