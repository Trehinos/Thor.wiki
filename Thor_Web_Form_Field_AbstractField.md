# AbstractField `abstract class`

**Namespace** : `Thor\Web\Form\Field\AbstractField`

## Public methods

* [__construct](#__construct)()
* [getName](#getName)()
* [getValue](#getValue)()
* [setValue](#setValue)()
* [getParent](#getParent)()
* [setAttribute](#setAttribute)()
* [getAttributes](#getAttributes)()
* [getAttribute](#getAttribute)()
* [addChild](#addChild)()
* [setName](#setName)()
* [getData](#getData)()
* [getChildren](#getChildren)()
* [getHtml](#getHtml)()
* [setData](#setData)()

## Public methods

### `__construct()`
#### Parameters

* `string $type`
* `string $name`
* `?string $value = null`
* `bool $readOnly = false`
* `bool $required = false`
* `?string $htmlClass = null`

### `getName()`
#### Return type : `string`

### `getValue()`
#### Return type : `?string`

### `setValue()`
#### Parameters

* `mixed $value`

### `getParent()`
#### Return type : `?Thor\Web\Node`

### `setAttribute()`
#### Parameters

* `string $name`
* `string|bool|null $value`

### `getAttributes()`
#### Return type : `array`

### `getAttribute()`
#### Parameters

* `string $name`

#### Return type : `?string`

### `addChild()`
#### Parameters

* `Thor\Web\Node $node`

### `setName()`
#### Parameters

* `string $name`

### `getData()`
#### Return type : `string`

### `getChildren()`
#### Return type : `array`

### `getHtml()`
#### Return type : `string`

### `setData()`
#### Parameters

* `mixed $data`


