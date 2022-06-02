# AbstractPdoRow `abstract class`

> **FQN** : `Thor\Database\PdoTable\PdoTable\AbstractPdoRow`  
> **Extends** : [BasePdoRow](Thor_Database_PdoTable_PdoTable_BasePdoRow)  
> **Implements** : [PdoRowInterface](Thor_Database_PdoTable_PdoTable_PdoRowInterface), [HasPublicId](Thor_Database_PdoTable_HasPublicId)  

  Merges BasePdoRow and HasPublicId.

## Summary

### Public methods

* [__construct](#__construct)()
* [getPublicId](#getPublicId)() :  Gets the public_id of this class...
* [generatePublicId](#generatePublicId)() :  Generates a new GUID formatted public_id...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `?string` `$public_id = null`
* `array` `$primaries = []`

<hr>

#### `getPublicId()`
  Gets the public_id of this class.

##### Return type : `?string`

<hr>

#### `generatePublicId()`
  Generates a new GUID formatted public_id..

<hr>


