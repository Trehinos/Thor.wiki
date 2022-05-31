# DbUser `class`

**Namesepace** : `Thor\Framework\Security\DbUser`

This extension of BaseUser gives a way to have an Identity stored in DB.

## Static methods

* [getIndexes](#getIndexes)() : 

* [getTableAttributes](#getTableAttributes)() : Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)() : 

* [getPrimaryKeys](#getPrimaryKeys)() : 

* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterface.


## Public methods

* [__construct](#__construct)() : 

* [setUsername](#setUsername)() : 

* [setPwdHashFrom](#setPwdHashFrom)() : 

* [getIdentifier](#getIdentifier)() : 

* [isPassword](#isPassword)() : Returns true if the specified clear password correspond this user's password.

* [hasPassword](#hasPassword)() : 

* [hasPermission](#hasPermission)() : 

* [addPermission](#addPermission)() : 

* [removePermission](#removePermission)() : 

* [getPermissions](#getPermissions)() : 

* [setPermissions](#setPermissions)() : 

* [setParameter](#setParameter)() : 

* [getParameter](#getParameter)() : 

* [getParameters](#getParameters)() : 

* [getIndexes](#getIndexes)() : 

* [getTableAttributes](#getTableAttributes)() : Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

* [toPdoArray](#toPdoArray)() : PDOStatement::fetch().

* [getPdoColumnsDefinitions](#getPdoColumnsDefinitions)() : 

* [getPrimaryKeys](#getPrimaryKeys)() : 

* [getPdoTable](#getPdoTable)() : Gets the PdoTable representing the table information of this PdoRowInterface.

* [fromPdoArray](#fromPdoArray)() : This method hydrates the object from the $pdoArray array.  
  If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

* [getPrimary](#getPrimary)() : 

* [getFormerPrimary](#getFormerPrimary)() : 

* [reset](#reset)() : Sets the PdoRowTrait SQL table row primary key  as synced with the DB

* [getPrimaryString](#getPrimaryString)() : 

* [setPrimary](#setPrimary)() : Sets primary key(s).

* [getPublicId](#getPublicId)() : Gets the public_id of this class.

* [generatePublicId](#generatePublicId)() : Generates a new GUID formatted public_id..


## Static methods

### `getIndexes()`


#### Return type : `array`

### `getTableAttributes()`
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

#### Return type : `array`

### `getPdoColumnsDefinitions()`


#### Return type : `array`

### `getPrimaryKeys()`


#### Return type : `array`

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`


## Public methods

### `__construct()`


#### Parameters

* `?int $id = null`
* `string $username = ""`
* `string $clearPassword = ""`
* `array $permissions = []`
* `array $parameters = []`
* `?string $public_id = null`

#### Return type : ``

### `setUsername()`


#### Parameters

* `string $username`

#### Return type : `void`

### `setPwdHashFrom()`


#### Parameters

* `string $clearPassword`

#### Return type : `void`

### `getIdentifier()`


#### Return type : `string`

### `isPassword()`
Returns true if the specified clear password correspond this user's password.

#### Parameters

* `string $clearPassword`

#### Return type : `bool`

### `hasPassword()`


#### Return type : `bool`

### `hasPermission()`


#### Parameters

* `string $permission`

#### Return type : `bool`

### `addPermission()`


#### Parameters

* `string $permission`

#### Return type : `void`

### `removePermission()`


#### Parameters

* `string $permission`

#### Return type : `void`

### `getPermissions()`


#### Return type : `array`

### `setPermissions()`


#### Parameters

* `array $permissions`

#### Return type : `void`

### `setParameter()`


#### Parameters

* `string $key`
* `mixed $value`

#### Return type : `void`

### `getParameter()`


#### Parameters

* `string $key`

#### Return type : `mixed`

### `getParameters()`


#### Return type : `array`

### `getIndexes()`


#### Return type : `array`

### `getTableAttributes()`
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

#### Return type : `array`

### `toPdoArray()`
PDOStatement::fetch().

#### Return type : `array`

### `getPdoColumnsDefinitions()`


#### Return type : `array`

### `getPrimaryKeys()`


#### Return type : `array`

### `getPdoTable()`
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type : `Thor\Database\PdoTable\PdoTable\Attributes\PdoTable`

### `fromPdoArray()`
This method hydrates the object from the $pdoArray array.  
  If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* `array $pdoArray`
* `bool $fromDb = false`

#### Return type : `void`

### `getPrimary()`


#### Return type : `array`

### `getFormerPrimary()`


#### Return type : `array`

### `reset()`
Sets the PdoRowTrait SQL table row primary key  as synced with the DB

#### Return type : `void`

### `getPrimaryString()`


#### Return type : `string`

### `setPrimary()`
Sets primary key(s).

#### Parameters

* `array $primary`

#### Return type : `void`

### `getPublicId()`
Gets the public_id of this class.

#### Return type : `?string`

### `generatePublicId()`
Generates a new GUID formatted public_id..

#### Return type : `void`


