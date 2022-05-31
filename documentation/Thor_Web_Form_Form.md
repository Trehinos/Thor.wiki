# Form `abstract class`

**Namesepace** : `Thor\Web\Form\Form`



## Static methods

### function formDefinition : array



## Public methods

### function __construct : 


#### Parameters

* string $action
* Thor\Http\Request\HttpMethod $method = (not string)

### function getAction : string


### function getMethod : Thor\Http\Request\HttpMethod


### function getFieldValues : array


### function getFieldValue : mixed


#### Parameters

* string $name

### function setFieldsData : void


#### Parameters

* array $data

### function setFields : void


#### Parameters

* array $data

### function getField : ?Thor\Web\Form\Field\FieldInterface


#### Parameters

* string $name

### function getFields : array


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

### function formDefinition : array



