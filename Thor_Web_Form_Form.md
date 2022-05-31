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

<hr>


## Public methods

### `__construct()`
#### Parameters

* `string $action`
* `Thor\Http\Request\HttpMethod $method = (...)`

<hr>

### `getAction()`
#### Return type : `string`

<hr>

### `getMethod()`
#### Return type : `Thor\Http\Request\HttpMethod`

<hr>

### `getFieldValues()`
#### Return type : `array`

<hr>

### `getFieldValue()`
#### Parameters

* `string $name`

#### Return type : `mixed`

<hr>

### `setFieldsData()`
#### Parameters

* `array $data`

<hr>

### `setFields()`
#### Parameters

* `array $data`

<hr>

### `getField()`
#### Parameters

* `string $name`

#### Return type : `?Thor\Web\Form\Field\FieldInterface`

<hr>

### `getFields()`
#### Return type : `array`

<hr>

### `getParent()`
#### Return type : `?Thor\Web\Node`

<hr>

### `setAttribute()`
#### Parameters

* `string $name`
* `string|bool|null $value`

<hr>

### `getAttributes()`
#### Return type : `array`

<hr>

### `getAttribute()`
#### Parameters

* `string $name`

#### Return type : `?string`

<hr>

### `addChild()`
#### Parameters

* `Thor\Web\Node $node`

<hr>

### `getName()`
#### Return type : `string`

<hr>

### `setName()`
#### Parameters

* `string $name`

<hr>

### `getData()`
#### Return type : `string`

<hr>

### `getChildren()`
#### Return type : `array`

<hr>

### `getHtml()`
#### Return type : `string`

<hr>

### `setData()`
#### Parameters

* `mixed $data`

<hr>

### `formDefinition()`
#### Return type : `array`

<hr>


