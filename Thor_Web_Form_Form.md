# Form `abstract class`

**Namesepace** : `Thor\Web\Form\Form`



## Static methods

### function formDefinition()


#### Return type

array
## Public methods

### function __construct()


#### Parameters

* string $action
* Thor\Http\Request\HttpMethod $method = (not string)

#### Return type

### function getAction()


#### Return type

string### function getMethod()


#### Return type

Thor\Http\Request\HttpMethod### function getFieldValues()


#### Return type

array### function getFieldValue()


#### Parameters

* string $name

#### Return type

mixed### function setFieldsData()


#### Parameters

* array $data

#### Return type

void### function setFields()


#### Parameters

* array $data

#### Return type

void### function getField()


#### Parameters

* string $name

#### Return type

?Thor\Web\Form\Field\FieldInterface### function getFields()


#### Return type

array### function getParent()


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

void### function formDefinition()


#### Return type

array
