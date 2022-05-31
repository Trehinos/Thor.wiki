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

### `setNode()`
### `getContent()`
#### Return type : `string`

### `getFilename()`
#### Return type : `string`

### `getType()`
#### Return type : `Thor\Web\Assets\AssetType`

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


## Public properties

### `type:Thor\Web\Assets\AssetType`
### `name:string`
### `filename:string`
### `uri:Thor\Http\UriInterface`

