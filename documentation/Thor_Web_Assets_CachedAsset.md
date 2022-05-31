# CachedAsset `class`

**Namesepace** : `Thor\Web\Assets\CachedAsset`



## Public methods

### function __construct : 


#### Parameters

* Thor\Web\Assets\AssetType $type
* string $filename
* Thor\Http\Uri $uri
* array $fileList = []
* DateInterval|int|null $ttl = null
* string $cacheHostPath = ""
* string $cacheFilePath = ""

### function hasExpired : bool
Returns true if the item has expired.

### function getCacheFilename : string


### function cache : void


### function getFilename : string


### function setNode : void


### function getContent : string


### function getType : Thor\Web\Assets\AssetType


### function getParent : ?Thor\Web\Node


### function setAttribute : void


#### Parameters

* string $name
* string|bool|null $value

### function getAttributes : array


### function getAttribute : ?string


#### Parameters

* string $name

### function addChild : void


#### Parameters

* Thor\Web\Node $node

### function getName : string


### function setName : void


#### Parameters

* string $name

### function getData : string


### function getChildren : array


### function getHtml : string


### function setData : void


#### Parameters

* mixed $data


## Public properties

### type:Thor\Web\Assets\AssetType
### name:string
### filename:string
### uri:Thor\Http\UriInterface

