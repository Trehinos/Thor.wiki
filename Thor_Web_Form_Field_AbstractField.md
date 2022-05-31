# AbstractField `abstract class`

**Namesepace** : `Thor\Web\Form\Field\AbstractField`



## Public methods

* [__construct](#__construct)() : 

* [getName](#getName)() : 

* [getValue](#getValue)() : 

* [setValue](#setValue)() : 

* [getParent](#getParent)() : 

* [setAttribute](#setAttribute)() : 

* [getAttributes](#getAttributes)() : 

* [getAttribute](#getAttribute)() : 

* [addChild](#addChild)() : 

* [setName](#setName)() : 

* [getData](#getData)() : 

* [getChildren](#getChildren)() : 

* [getHtml](#getHtml)() : 

* [setData](#setData)() : 


## Public methods

### `__construct()`


#### Parameters

* `string $type`
* `string $name`
* `?string $value = null`
* `bool $readOnly = false`
* `bool $required = false`
* `?string $htmlClass = null`

#### Return type : ``

### `getName()`


#### Return type : `string`

### `getValue()`


#### Return type : `?string`

### `setValue()`


#### Parameters

* `mixed $value`

#### Return type : `void`

### `getParent()`


#### Return type : `?Thor\Web\Node`

### `setAttribute()`


#### Parameters

* `string $name`
* `string|bool|null $value`

#### Return type : `void`

### `getAttributes()`


#### Return type : `array`

### `getAttribute()`


#### Parameters

* `string $name`

#### Return type : `?string`

### `addChild()`


#### Parameters

* `Thor\Web\Node $node`

#### Return type : `void`

### `setName()`


#### Parameters

* `string $name`

#### Return type : `void`

### `getData()`


#### Return type : `string`

### `getChildren()`


#### Return type : `array`

### `getHtml()`


#### Return type : `string`

### `setData()`


#### Parameters

* `mixed $data`

#### Return type : `void`


