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

<hr>


## Public methods

### `formDefinition()`
#### Return type : `array`

<hr>

### `getAction()`
#### Return type : `string`

<hr>

### `getMethod()`
#### Return type : `Thor\Http\Request\HttpMethod`

<hr>

### `setFields()`
#### Parameters

* `array $data`

<hr>

### `setData()`
#### Parameters

* `mixed $data`

<hr>

### `getFields()`
#### Return type : `array`

<hr>

### `getField()`
#### Parameters

* `string $name`

#### Return type : `?Thor\Web\Form\Field\FieldInterface`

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


