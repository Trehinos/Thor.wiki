# Node `class`

> **FQN** : `Thor\Web\Node`  
> **Implements** : [NodeInterface](Thor_Web_NodeInterface)  

## Summary

### Public methods

* [__construct](#__construct)()
* [getParent](#getParent)()
* [setAttribute](#setAttribute)()
* [getAttributes](#getAttributes)()
* [getAttribute](#getAttribute)()
* [addChild](#addChild)()
* [getName](#getName)()
* [setName](#setName)()
* [getData](#getData)()
* [getChildren](#getChildren)()
* [getHtml](#getHtml)()
* [setData](#setData)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$name`
* [Node](Thor_Web_Node) `$parent = null`

<hr>

#### `getParent()`
##### Return type : [Node](Thor_Web_Node)

<hr>

#### `setAttribute()`
##### Parameters

* `string` `$name`
* `string`|`bool`|`null` `$value`

<hr>

#### `getAttributes()`
##### Return type : `array`

<hr>

#### `getAttribute()`
##### Parameters

* `string` `$name`

##### Return type : `?string`

<hr>

#### `addChild()`
##### Parameters

* [Node](Thor_Web_Node) `$node`

<hr>

#### `getName()`
##### Return type : `string`

<hr>

#### `setName()`
##### Parameters

* `string` `$name`

<hr>

#### `getData()`
##### Return type : `string`

<hr>

#### `getChildren()`
##### Return type : `array`

<hr>

#### `getHtml()`
##### Return type : `string`

<hr>

#### `setData()`
##### Parameters

* `mixed` `$data`

<hr>


