# Asset `class`

**Namesepace** : `Thor\Web\Assets\Asset`



## Public methods

### function __construct : 


#### Parameters

* Thor\Web\Assets\AssetType $type
* string $name
* string $filename
* Thor\Http\UriInterface $uri
* ?Thor\Stream\StreamInterface $file = null

### function setNode : void


### function getContent : string


### function getFilename : string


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

