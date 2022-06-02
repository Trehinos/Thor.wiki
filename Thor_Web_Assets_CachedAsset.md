# CachedAsset `class`

> **FQN** : `Thor\Web\Assets\CachedAsset`  
> **Extends** : [MergedAsset](Thor_Web_Assets_MergedAsset)  
> **Implements** : [NodeInterface](Thor_Web_NodeInterface), [AssetInterface](Thor_Web_Assets_AssetInterface)  

## Summary

### Public properties

* $type `:Thor\Web\Assets\AssetType`
* $name `:string`
* $filename `:string`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [__construct](#__construct)()
* [hasExpired](#hasExpired)() :  Returns true if the item has expired...
* [getCacheFilename](#getCacheFilename)()
* [cache](#cache)()
* [getFilename](#getFilename)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* [AssetType](Thor_Web_Assets_AssetType) `$type`
* `string` `$filename`
* [Uri](Thor_Http_Uri) `$uri`
* `array` `$fileList = []`
* `DateInterval`|`int`|`null` `$ttl = null`
* `string` `$cacheHostPath = ""`
* `string` `$cacheFilePath = ""`

<hr>

#### `hasExpired()`
  Returns true if the item has expired.

##### Return type : `bool`

<hr>

#### `getCacheFilename()`
##### Return type : `string`

<hr>

#### `cache()`
<hr>

#### `getFilename()`
##### Return type : `string`

<hr>


