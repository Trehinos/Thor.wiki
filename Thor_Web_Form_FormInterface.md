# FormInterface `interface`

**Namespace** : `Thor\Web\Form\FormInterface`

## Static methods

* [formDefinition](#formDefinition)()1

## Public methods

* [formDefinition](#formDefinition)()1
* [getAction](#getAction)()1
* [getMethod](#getMethod)()1
* [setFields](#setFields)()1
* [setData](#setData)()1
* [getFields](#getFields)()1
* [getField](#getField)()1
* [getParent](#getParent)()1
* [setAttribute](#setAttribute)()1
* [getAttributes](#getAttributes)()1
* [getAttribute](#getAttribute)()1
* [addChild](#addChild)()1
* [getName](#getName)()1
* [setName](#setName)()1
* [getData](#getData)()1
* [getChildren](#getChildren)()1
* [getHtml](#getHtml)()1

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

#### Return type : `void`

### `setData()`
#### Parameters

* `mixed $data`

#### Return type : `void`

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

### `getName()`
#### Return type : `string`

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


