# Asset `class`

**Namesepace** : `Thor\Web\Assets\Asset`



## Public methods

### function __construct()


#### Parameters

* Thor\Web\Assets\AssetType $type
* string $name
* string $filename
* Thor\Http\UriInterface $uri
* ?Thor\Stream\StreamInterface $file = null

#### Return type

### function setNode()


#### Return type

void### function getContent()


#### Return type

string### function getFilename()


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

