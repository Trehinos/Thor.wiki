# DbUser `class`

> **FQN** : `Thor\Framework\Security\DbUser`  
> **Extends** : [BaseUser](Thor_Security_Identity_BaseUser)  
> **Implements** : [IdentityInterface](Thor_Security_Identity_IdentityInterface), [HasPassword](Thor_Security_Identity_HasPassword), [HasPermissions](Thor_Security_Authorization_HasPermissions), [HasParameters](Thor_Security_Identity_HasParameters), [PdoRowInterface](Thor_Database_PdoTable_PdoTable_PdoRowInterface), [HasPublicId](Thor_Database_PdoTable_HasPublicId)  

  This extension of BaseUser gives a way to have an Identity stored in DB.

## Attributes

* `#[PdoTable('user', ["id"], 'id')]`
* `#[PdoColumn('id', IntegerType {"size":10}, false)]`
* `#[PdoColumn('username', StringType {"size":255}, false)]`
* `#[PdoColumn('hash', StringType {"size":255}, false)]`
* `#[PdoColumn('permissions', ArrayType {}, false)]`
* `#[PdoColumn('parameters', ArrayType {}, false)]`
* `#[PdoIndex(["username"], true)]`
## Summary

### Static methods

* [getIndexes](#getIndexes)()
* [getTableAttributes](#getTableAttributes)() :  Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes...
* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)()
* [getPrimaryKeys](#getPrimaryKeys)()
* [getPdoTable](#getPdoTable)() :  Gets the PdoTable representing the table information of this PdoRowInterfa...

### Public methods

* [__construct](#__construct)()
* [setUsername](#setUsername)()
* [setPwdHashFrom](#setPwdHashFrom)()
* [toPdoArray](#toPdoArray)()
* [fromPdoArray](#fromPdoArray)() :  This method hydrates the object from the $pdoArray array...
* [getPrimary](#getPrimary)()
* [getFormerPrimary](#getFormerPrimary)()
* [reset](#reset)() :  Sets the PdoRowTrait SQL table row primary key  as synced with the DB ...
* [getPrimaryString](#getPrimaryString)()
* [setPrimary](#setPrimary)() :  Sets primary key(s)...
* [getPublicId](#getPublicId)() :  Gets the public_id of this class...
* [generatePublicId](#generatePublicId)() :  Generates a new GUID formatted public_id...

## Details

### Static methods

#### `getIndexes()`
##### Return type : `array`

<hr>

#### `getTableAttributes()`
  Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

##### Attributes

* `#[ArrayShape({"table":"Thor\\Database\\PdoTable\\PdoTable\\Attributes\\PdoTable","columns":"array","indexes":"array","foreign_keys":"array"})]`
##### Return type : `array`

<hr>

#### `getPdoColumnsDefinitions()`
##### Return type : `array`

<hr>

#### `getPrimaryKeys()`
##### Return type : `array`

<hr>

#### `getPdoTable()`
  Gets the PdoTable representing the table information of this PdoRowInterface.

##### Return type : [PdoTable](Thor_Database_PdoTable_PdoTable_Attributes_PdoTable)

<hr>


### Public methods

#### `__construct()`
##### Parameters

* `?int` `$id = null`
* `string` `$username = ""`
* `string` `$clearPassword = ""`
* `array` `$permissions = []`
* `array` `$parameters = []`
* `?string` `$public_id = null`

<hr>

#### `setUsername()`
##### Parameters

* `string` `$username`

<hr>

#### `setPwdHashFrom()`
##### Parameters

* `string` `$clearPassword`

<hr>

#### `toPdoArray()`
##### Return type : `array`

<hr>

#### `fromPdoArray()`
  This method hydrates the object from the $pdoArray array.  
 If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

##### Parameters

* `array` `$pdoArray`
* `bool` `$fromDb = false`

<hr>

#### `getPrimary()`
##### Return type : `array`

<hr>

#### `getFormerPrimary()`
##### Return type : `array`

<hr>

#### `reset()`
  Sets the PdoRowTrait SQL table row primary key  as synced with the DB

<hr>

#### `getPrimaryString()`
##### Attributes

* `#[Pure()]`
##### Return type : `string`

<hr>

#### `setPrimary()`
  Sets primary key(s).

##### Parameters

* `array` `$primary`

<hr>

#### `getPublicId()`
  Gets the public_id of this class.

##### Return type : `?string`

<hr>

#### `generatePublicId()`
  Generates a new GUID formatted public_id..

<hr>


