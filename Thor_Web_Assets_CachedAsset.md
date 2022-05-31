# CachedAsset `class`

**Namesepace** : `Thor\Web\Assets\CachedAsset`



## Public methods

### function __construct()


#### Parameters

* Thor\Web\Assets\AssetType $type
* string $filename
* Thor\Http\Uri $uri
* array $fileList = []
* DateInterval|int|null $ttl = null
* string $cacheHostPath = ""
* string $cacheFilePath = ""

#### Return type

### function hasExpired()
Returns true if the item has expired.

#### Return type

bool### function getCacheFilename()


#### Return type

string### function cache()


#### Return type

void### function getFilename()


#### Return type

string### function setNode()


#### Return type

void### function getContent()


#### Return type

string### function getType()


#### Return type

Thor\Web\Assets\AssetType### function getParent()


#### Return type

?Thor\Web\Node### function setAttribute()


#### Parameters

* string $name
* string|bool|null $value

#### Return type

void### function getAttributes()


#### Return type

array### function getAttribute()


#### Parameters

* string $name

#### Return type

?string### function addChild()


#### Parameters

* Thor\Web\Node $node

#### Return type

void### function getName()


#### Return type

string### function setName()


#### Parameters

* string $name

#### Return type

void### function getData()


#### Return type

string### function getChildren()


#### Return type

array### function getHtml()


#### Return type

string### function setData()


#### Parameters

* mixed $data

#### Return type

void
## Public properties

### type:Thor\Web\Assets\AssetType
### name:string
### filename:string
### uri:Thor\Http\UriInterface

