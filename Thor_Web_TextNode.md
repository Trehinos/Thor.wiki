# TextNode `final class`

**Namespace** : `Thor\Web\TextNode`

## Public methods

* [__construct](#__construct)()
* [getHtml](#getHtml)()
* [getChildren](#getChildren)()
* [addChild](#addChild)()
* [setAttribute](#setAttribute)()
* [setName](#setName)()
* [setData](#setData)()
* [getData](#getData)()
* [getParent](#getParent)()
* [getAttributes](#getAttributes)()
* [getAttribute](#getAttribute)()
* [getName](#getName)()

## Public methods

### `__construct()`
#### Parameters

* `string $data`
* `?Thor\Web\Node $parent = null`

### `getHtml()`
#### Return type : `string`

### `getChildren()`
#### Return type : `array`

### `addChild()`
#### Parameters

* `Thor\Web\Node $node`

### `setAttribute()`
#### Parameters

* `string $name`
* `string|bool|null $value`

### `setName()`
#### Parameters

* `string $name`

### `setData()`
#### Parameters

* `mixed $data`

### `getData()`
#### Return type : `string`

### `getParent()`
#### Return type : `?Thor\Web\Node`

### `getAttributes()`
#### Return type : `array`

### `getAttribute()`
#### Parameters

* `string $name`

#### Return type : `?string`

### `getName()`
#### Return type : `string`


