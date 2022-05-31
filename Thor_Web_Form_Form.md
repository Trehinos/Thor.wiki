# Form `abstract class`

**Namespace** : `Thor\Web\Form\Form`

## Static methods

* [formDefinition](#formDefinition)()

## Public methods

* [__construct](#__construct)()
* [getAction](#getAction)()
* [getMethod](#getMethod)()
* [getFieldValues](#getFieldValues)()
* [getFieldValue](#getFieldValue)()
* [setFieldsData](#setFieldsData)()
* [setFields](#setFields)()
* [getField](#getField)()
* [getFields](#getFields)()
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
* [formDefinition](#formDefinition)()

## Static methods

### `formDefinition()`
#### Return type : `array`


## Public methods

### `__construct()`
#### Parameters

* `string $action`
* `Thor\Http\Request\HttpMethod $method = (...)`

### `getAction()`
#### Return type : `string`

### `getMethod()`
#### Return type : `Thor\Http\Request\HttpMethod`

### `getFieldValues()`
#### Return type : `array`

### `getFieldValue()`
#### Parameters

* `string $name`

#### Return type : `mixed`

### `setFieldsData()`
#### Parameters

* `array $data`

### `setFields()`
#### Parameters

* `array $data`

### `getField()`
#### Parameters

* `string $name`

#### Return type : `?Thor\Web\Form\Field\FieldInterface`

### `getFields()`
#### Return type : `array`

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

### `setData()`
#### Parameters

* `mixed $data`

### `formDefinition()`
#### Return type : `array`


