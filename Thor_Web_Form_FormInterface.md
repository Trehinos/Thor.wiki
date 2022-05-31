# FormInterface `interface`

**Namespace** : `Thor\Web\Form\FormInterface`

## Static methods

* [formDefinition](#formDefinition)()

## Public methods

* [formDefinition](#formDefinition)()
* [getAction](#getAction)()
* [getMethod](#getMethod)()
* [setFields](#setFields)()
* [setData](#setData)()
* [getFields](#getFields)()
* [getField](#getField)()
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

## Static methods

### `formDefinition()`
#### Return type : `array`


## Public methods

### `formDefinition()`
#### Return type : `array`

### `getAction()`
#### Return type : `string`

### `getMethod()`
#### Return type : `Thor\Http\Request\HttpMethod`

### `setFields()`
#### Parameters

* `array $data`

### `setData()`
#### Parameters

* `mixed $data`

### `getFields()`
#### Return type : `array`

### `getField()`
#### Parameters

* `string $name`

#### Return type : `?Thor\Web\Form\Field\FieldInterface`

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

### `getName()`
#### Return type : `string`

### `setName()`
#### Parameters

* `string $name`

### `getData()`
#### Return type : `string`

### `getChildren()`
#### Return type : `array`

### `getHtml()`
#### Return type : `string`


