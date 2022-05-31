# FormInterface `interface`

**Namesepace** : `Thor\Web\Form\FormInterface`



## Static methods

### function formDefinition : array



## Public methods

### function formDefinition : array


### function getAction : string


### function getMethod : Thor\Http\Request\HttpMethod


### function setFields : void


#### Parameters

* array $data

### function setData : void


#### Parameters

* mixed $data

### function getFields : array


### function getField : ?Thor\Web\Form\Field\FieldInterface


#### Parameters

* string $name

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



