# Arrays `final class`

> **FQN** : `Thor\Tools\Arrays`  

## Summary

### Static methods

* [turnOver](#turnOver)() :  Transform an array  [ 

      0 => ['KEY' => 'VALUE', 'KEY2' => '', ...

## Details

### Static methods

#### `turnOver()`
  Transform an array  [

       0 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
       1 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
       2 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
       3 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
       ...
  ]  into an array  [

       'KEY' => [0 => 'VALUE', 1 => '', 2 => '', 3 => ''...],
       'KEY2' => [0 => 'VALUE', 1 => '', 2 => '', 3 => ''...],
       ...
  ]

##### Parameters

* `array` `$input`

##### Return type : `array`

<hr>


