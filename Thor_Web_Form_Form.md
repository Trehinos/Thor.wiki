# Form `abstract class`

**Namespace** : `Thor\Web\Form\Form`

## Static methods

* [formDefinition](#formDefinition)()1

## Public methods

* [__construct](#__construct)()1
* [getAction](#getAction)()1
* [getMethod](#getMethod)()1
* [getFieldValues](#getFieldValues)()1
* [getFieldValue](#getFieldValue)()1
* [setFieldsData](#setFieldsData)()1
* [setFields](#setFields)()1
* [getField](#getField)()1
* [getFields](#getFields)()1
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
* [setData](#setData)()1
* [formDefinition](#formDefinition)()1

## Static methods

### `formDefinition()`
#### Return type : `array`


## Public methods

### `__construct()`
#### Parameters

* `string $action`
* `Thor\Http\Request\HttpMethod $method = (...)`

#### Return type : ``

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

#### Return type : `void`

### `setFields()`
#### Parameters

* `array $data`

#### Return type : `void`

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

### `setData()`
#### Parameters

* `mixed $data`

#### Return type : `void`

### `formDefinition()`
#### Return type : `array`


