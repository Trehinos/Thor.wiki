# FormInterface `interface`

**Namesepace** : `Thor\Web\Form\FormInterface`



## Static methods

### function formDefinition()


#### Return type

array
## Public methods

### function formDefinition()


#### Return type

array### function getAction()


#### Return type

string### function getMethod()


#### Return type

Thor\Http\Request\HttpMethod### function setFields()


#### Parameters

* array $data

#### Return type

void### function setData()


#### Parameters

* mixed $data

#### Return type

void### function getFields()


#### Return type

array### function getField()


#### Parameters

* string $name

#### Return type

?Thor\Web\Form\Field\FieldInterface### function getParent()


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

string
