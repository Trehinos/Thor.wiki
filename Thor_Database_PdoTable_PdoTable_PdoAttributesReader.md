# PdoAttributesReader `final class`

> **FQN** : `Thor\Database\PdoTable\PdoTable\PdoAttributesReader`  

  Class used to read PdoTable\Attributes of a class extending PdoRowInterface.

## Summary

### Static methods

* [pdoTableInformation](#pdoTableInformation)() :  Returns attributes of the specified class...

### Public methods

* [__construct](#__construct)()
* [getAttributes](#getAttributes)() :  Returns attributes of the read class...

## Details

### Static methods

#### `pdoTableInformation()`
  Returns attributes of the specified class.

##### Parameters

* `string` `$className`

##### Attributes

* `#[ArrayShape({"table":"Thor\\Database\\PdoTable\\PdoTable\\Attributes\\PdoTable","columns":"array","indexes":"array","foreign_keys":"array"})]`
##### Return type : `array`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* `string` `$classname`

<hr>

#### `getAttributes()`
  Returns attributes of the read class.

##### Attributes

* `#[ArrayShape({"table":"Thor\\Database\\PdoTable\\PdoTable\\Attributes\\PdoTable","columns":"array","indexes":"array","foreign_keys":"array"})]`
##### Return type : `array`

<hr>


