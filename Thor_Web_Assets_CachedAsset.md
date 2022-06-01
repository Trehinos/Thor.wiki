# CachedAsset `class`

> **Extends** : [MergedAsset](Thor\Web\Assets\MergedAsset)  
> **Implements** : [NodeInterface](Thor_Web_NodeInterface), [AssetInterface](Thor_Web_Assets_AssetInterface)  
> **Namespace** : `Thor\Web\Assets\CachedAsset`

## Public properties

* $type `:Thor\Web\Assets\AssetType`
* $name `:string`
* $filename `:string`
* $uri `:Thor\Http\UriInterface`

## Public methods

* [__construct](#__construct)()
* [hasExpired](#hasExpired)() : Returns true if the item has expired...
* [getCacheFilename](#getCacheFilename)()
* [cache](#cache)()
* [getFilename](#getFilename)()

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

<hr>

### `hasExpired()`
Returns true if the item has expired.

#### Return type : `bool`

<hr>

### `getCacheFilename()`
#### Return type : `string`

<hr>

### `cache()`
<hr>

### `getFilename()`
#### Return type : `string`

<hr>


