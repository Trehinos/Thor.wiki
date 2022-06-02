# BinaryNode `class`

> **FQN** : `Thor\Structures\BinaryNode`  

## Summary

### Public properties

* $value `:mixed`

### Static methods

* [depthArray](#depthArray)()
* [breadthArray](#breadthArray)()

### Public methods

* [__construct](#__construct)()
* [left](#left)()
* [right](#right)()
* [leftNode](#leftNode)()
* [rightNode](#rightNode)()
* [hasLeft](#hasLeft)()
* [hasRight](#hasRight)()
* [isLeaf](#isLeaf)()
* [has](#has)()
* [each](#each)()

## Details

### Static methods

#### `depthArray()`
##### Parameters

* [BinaryNode](Thor_Structures_BinaryNode) `$tree`
* [BinaryOrder](Thor_Structures_BinaryOrder) `$order = (...)`

##### Return type : `array`

<hr>

#### `breadthArray()`
##### Parameters

* [BinaryNode](Thor_Structures_BinaryNode) `$tree`

##### Return type : `array`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* `mixed` `$value`

<hr>

#### `left()`
##### Parameters

* `mixed` `$left = null`

##### Return type : `static`

<hr>

#### `right()`
##### Parameters

* `mixed` `$right = null`

##### Return type : `static`

<hr>

#### `leftNode()`
##### Return type : `?static`

<hr>

#### `rightNode()`
##### Return type : `?static`

<hr>

#### `hasLeft()`
##### Return type : `bool`

<hr>

#### `hasRight()`
##### Return type : `bool`

<hr>

#### `isLeaf()`
##### Return type : `bool`

<hr>

#### `has()`
##### Parameters

* `mixed` `$value`

##### Return type : `bool`

<hr>

#### `each()`
##### Parameters

* `callable` `$callback`
* [BinaryOrder](Thor_Structures_BinaryOrder) `$order = (...)`

##### Return type : `mixed`

<hr>


