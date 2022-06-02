# HasPublicIdTrait `trait`

> **FQN** : `Thor\Database\PdoTable\HasPublicIdTrait`  

  Adds a "public_id" column to a PdoRowInterface.

## Attributes

* `#[PdoColumn('public_id', StringType {"size":255}, false)]`
* `#[PdoIndex(["public_id"], true)]`
## Summary

### Public methods

* [getPublicId](#getPublicId)() :  Gets the public_id of this class...
* [generatePublicId](#generatePublicId)() :  Generates a new GUID formatted public_id...

## Details

### Public methods

#### `getPublicId()`
  Gets the public_id of this class.

##### Return type : `?string`

<hr>

#### `generatePublicId()`
  Generates a new GUID formatted public_id..

<hr>


