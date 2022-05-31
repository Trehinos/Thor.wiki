# CachedAsset `class`

**Namespace** : `Thor\Web\Assets\CachedAsset`

## Public methods

* [__construct](#__construct)()
* [hasExpired](#hasExpired)() : Returns true if the item has expired...
* [getCacheFilename](#getCacheFilename)()
* [cache](#cache)()
* [getFilename](#getFilename)()
* [setNode](#setNode)()
* [getContent](#getContent)()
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
* `string $filename`
* `Thor\Http\Uri $uri`
* `array $fileList = []`
* `DateInterval|int|null $ttl = null`
* `string $cacheHostPath = ""`
* `string $cacheFilePath = ""`

### `hasExpired()`
Returns true if the item has expired.  

#### Return type : `bool`

### `getCacheFilename()`
#### Return type : `string`

### `cache()`
### `getFilename()`
#### Return type : `string`

### `setNode()`
### `getContent()`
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

