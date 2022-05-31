# Asset `class`

**Namespace** : `Thor\Web\Assets\Asset`

## Public methods

* [__construct](#__construct)()1
* [setNode](#setNode)()1
* [getContent](#getContent)()1
* [getFilename](#getFilename)()1
* [getType](#getType)()1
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

## Public methods

### `__construct()`
#### Parameters

* `Thor\Web\Assets\AssetType $type`
* `string $name`
* `string $filename`
* `Thor\Http\UriInterface $uri`
* `?Thor\Stream\StreamInterface $file = null`

#### Return type : ``

### `setNode()`
#### Return type : `void`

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


## Public properties

### `type:Thor\Web\Assets\AssetType`
### `name:string`
### `filename:string`
### `uri:Thor\Http\UriInterface`

