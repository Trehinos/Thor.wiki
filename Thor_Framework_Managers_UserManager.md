# UserManager `final class`

**Namesepace** : `Thor\Framework\Managers\UserManager`

User manager class.

## Static methods

* [generatePassword](#generatePassword)() : Generates a random password.

* [getPermissions](#getPermissions)() : 

* [getPermissionLabelsFunction](#getPermissionLabelsFunction)() : 

* [getLanguages](#getLanguages)() : 


## Public methods

* [__construct](#__construct)() : 

* [generatePassword](#generatePassword)() : Generates a random password.

* [getPermissions](#getPermissions)() : 

* [getPermissionLabelsFunction](#getPermissionLabelsFunction)() : 

* [getLanguages](#getLanguages)() : 

* [createUser](#createUser)() : Creates a user with specified username and password and returns public ID.

* [updateUser](#updateUser)() : Updates a user in the database from its public ID.  
  Returns `false` if the query fail or the user has not been persisted yet.

* [setPassword](#setPassword)() : Sets the password of an existing user identified by the specified public ID.  
  Returns `false` if the query fail or the user has not been persisted yet.

* [deleteOne](#deleteOne)() : Deletes a user from its public ID.  
  Returns `false` if the query fail or the user has not been persisted yet.

* [getFromUsername](#getFromUsername)() : Gets a user from Database from its username.  
  Returns `null` if the user is not found.

* [verifyUserPassword](#verifyUserPassword)() : Verify if the clear password specified corresponds the user found with the specified public ID.  
  Returns true if it corresponds, false if not and null if the user is not found.

* [getFromPublicId](#getFromPublicId)() : Gets a user from Database from its public ID.  
  Returns `null` if the user is not found.

* [getUserCrud](#getUserCrud)() : Gets the CrudHelper of this manager.


## Static methods

### `generatePassword()`
Generates a random password.

#### Parameters

* `int $size = 16`

#### Return type : `string`

### `getPermissions()`


#### Return type : `array`

### `getPermissionLabelsFunction()`


#### Return type : `callable`

### `getLanguages()`


#### Return type : `array`


## Public methods

### `__construct()`


#### Parameters

* `Thor\Database\PdoTable\CrudHelper $userCrud`

#### Return type : ``

### `generatePassword()`
Generates a random password.

#### Parameters

* `int $size = 16`

#### Return type : `string`

### `getPermissions()`


#### Return type : `array`

### `getPermissionLabelsFunction()`


#### Return type : `callable`

### `getLanguages()`


#### Return type : `array`

### `createUser()`
Creates a user with specified username and password and returns public ID.

#### Parameters

* `string $username`
* `string $clearPassword`
* `array $permissions = []`

#### Return type : `string`

### `updateUser()`
Updates a user in the database from its public ID.  
  Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* `string $public_id`
* `?string $username = null`
* `?array $permissions = null`

#### Return type : `bool`

### `setPassword()`
Sets the password of an existing user identified by the specified public ID.  
  Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* `string $public_id`
* `string $password`

#### Return type : `bool`

### `deleteOne()`
Deletes a user from its public ID.  
  Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* `string $public_id`

#### Return type : `bool`

### `getFromUsername()`
Gets a user from Database from its username.  
  Returns `null` if the user is not found.

#### Parameters

* `string $username`

#### Return type : `?Thor\Framework\Security\DbUser`

### `verifyUserPassword()`
Verify if the clear password specified corresponds the user found with the specified public ID.  
  Returns true if it corresponds, false if not and null if the user is not found.

#### Parameters

* `string $public_id`
* `string $clearPassword`

#### Return type : `?bool`

### `getFromPublicId()`
Gets a user from Database from its public ID.  
  Returns `null` if the user is not found.

#### Parameters

* `string $public_id`

#### Return type : `?Thor\Framework\Security\DbUser`

### `getUserCrud()`
Gets the CrudHelper of this manager.

#### Return type : `Thor\Database\PdoTable\CrudHelper`


