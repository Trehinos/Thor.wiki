# AbstractField `abstract class`

**Namesepace** : `Thor\Web\Form\Field\AbstractField`



## Public methods

### function __construct()


#### Parameters

* string $type
* string $name
* ?string $value = null
* bool $readOnly = false
* bool $required = false
* ?string $htmlClass = null

#### Return type

### function getName()


#### Return type

string### function getValue()


#### Return type

?string### function setValue()


#### Parameters

* mixed $value

#### Return type

void### function getParent()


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

void### function setName()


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
