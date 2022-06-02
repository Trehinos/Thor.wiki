# Form `abstract class`

> **FQN** : `Thor\Web\Form\Form`  
> **Extends** : [Node](Thor_Web_Node)  
> **Implements** : [NodeInterface](Thor_Web_NodeInterface), [FormInterface](Thor_Web_Form_FormInterface)  

## Summary

### Public methods

* [__construct](#__construct)()
* [getAction](#getAction)()
* [getMethod](#getMethod)()
* [getFieldValues](#getFieldValues)()
* [getFieldValue](#getFieldValue)()
* [setFieldsData](#setFieldsData)()
* [setFields](#setFields)()
* [getField](#getField)()
* [getFields](#getFields)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$action`
* [HttpMethod](Thor_Http_Request_HttpMethod) `$method = (...)`

<hr>

#### `getAction()`
##### Return type : `string`

<hr>

#### `getMethod()`
##### Return type : [HttpMethod](Thor_Http_Request_HttpMethod)

<hr>

#### `getFieldValues()`
##### Return type : `array`

<hr>

#### `getFieldValue()`
##### Parameters

* `string` `$name`

##### Return type : `mixed`

<hr>

#### `setFieldsData()`
##### Parameters

* `array` `$data`

<hr>

#### `setFields()`
##### Parameters

* `array` `$data`

<hr>

#### `getField()`
##### Parameters

* `string` `$name`

##### Return type : [FieldInterface](Thor_Web_Form_Field_FieldInterface)

<hr>

#### `getFields()`
##### Return type : `array`

<hr>


