# CachedAsset `class`

**Namesepace** : `Thor\Web\Assets\CachedAsset`



## Public methods

* [__construct](#__construct)() : 

* [hasExpired](#hasExpired)() : Returns true if the item has expired.

* [getCacheFilename](#getCacheFilename)() : 

* [cache](#cache)() : 

* [getFilename](#getFilename)() : 

* [setNode](#setNode)() : 

* [getContent](#getContent)() : 

* [getType](#getType)() : 

* [getParent](#getParent)() : 

* [setAttribute](#setAttribute)() : 

* [getAttributes](#getAttributes)() : 

* [getAttribute](#getAttribute)() : 

* [addChild](#addChild)() : 

* [getName](#getName)() : 

* [setName](#setName)() : 

* [getData](#getData)() : 

* [getChildren](#getChildren)() : 

* [getHtml](#getHtml)() : 

* [setData](#setData)() : 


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

#### Return type : ``

### `hasExpired()`
Returns true if the item has expired.

#### Return type : `bool`

### `getCacheFilename()`


#### Return type : `string`

### `cache()`


#### Return type : `void`

### `getFilename()`


#### Return type : `string`

### `setNode()`


#### Return type : `void`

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

