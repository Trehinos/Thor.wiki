# Asset `class`

**Namespace** : `Thor\Web\Assets\Asset`

## Public methods

* [__construct](#__construct)()
* [setNode](#setNode)()
* [getContent](#getContent)()
* [getFilename](#getFilename)()
* [getType](#getType)()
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

## Public methods

### `__construct()`
#### Parameters

* `Thor\Web\Assets\AssetType $type`
* `string $name`
* `string $filename`
* `Thor\Http\UriInterface $uri`
* `?Thor\Stream\StreamInterface $file = null`

<hr>

### `setNode()`
<hr>

### `getContent()`
#### Return type : `string`

<hr>

### `getFilename()`
#### Return type : `string`

<hr>

### `getType()`
#### Return type : `Thor\Web\Assets\AssetType`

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


## Public properties

### `type:Thor\Web\Assets\AssetType`
### `name:string`
### `filename:string`
### `uri:Thor\Http\UriInterface`

