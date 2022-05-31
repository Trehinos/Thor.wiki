# UserManager `final class`

**Namespace** : `Thor\Framework\Managers\UserManager`

User manager class...
## Static methods

* [generatePassword](#generatePassword)() : Generates a random password...
* [getPermissions](#getPermissions)()
* [getPermissionLabelsFunction](#getPermissionLabelsFunction)()
* [getLanguages](#getLanguages)()

## Public methods

* [__construct](#__construct)()
* [generatePassword](#generatePassword)() : Generates a random password...
* [getPermissions](#getPermissions)()
* [getPermissionLabelsFunction](#getPermissionLabelsFunction)()
* [getLanguages](#getLanguages)()
* [createUser](#createUser)() : Creates a user with specified username and password and returns public ID...
* [updateUser](#updateUser)() : Updates a user in the database from its public ID...
* [setPassword](#setPassword)() : Sets the password of an existing user identified by the specified public ID...
* [deleteOne](#deleteOne)() : Deletes a user from its public ID...
* [getFromUsername](#getFromUsername)() : Gets a user from Database from its username...
* [verifyUserPassword](#verifyUserPassword)() : Verify if the clear password specified corresponds the user found with the ...
* [getFromPublicId](#getFromPublicId)() : Gets a user from Database from its public ID...
* [getUserCrud](#getUserCrud)() : Gets the CrudHelper of this manager...

## Static methods

### `generatePassword()`
Generates a random password.

#### Parameters

* `int $size = 16`

#### Return type : `string`

<hr>

### `getPermissions()`
#### Return type : `array`

<hr>

### `getPermissionLabelsFunction()`
#### Return type : `callable`

<hr>

### `getLanguages()`
#### Return type : `array`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `Thor\Database\PdoTable\CrudHelper $userCrud`

<hr>

### `generatePassword()`
Generates a random password.

#### Parameters

* `int $size = 16`

#### Return type : `string`

<hr>

### `getPermissions()`
#### Return type : `array`

<hr>

### `getPermissionLabelsFunction()`
#### Return type : `callable`

<hr>

### `getLanguages()`
#### Return type : `array`

<hr>

### `createUser()`
Creates a user with specified username and password and returns public ID.

#### Parameters

* `string $username`
* `string $clearPassword`
* `array $permissions = []`

#### Return type : `string`

<hr>

### `updateUser()`
Updates a user in the database from its public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* `string $public_id`
* `?string $username = null`
* `?array $permissions = null`

#### Return type : `bool`

<hr>

### `setPassword()`
Sets the password of an existing user identified by the specified public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* `string $public_id`
* `string $password`

#### Return type : `bool`

<hr>

### `deleteOne()`
Deletes a user from its public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* `string $public_id`

#### Return type : `bool`

<hr>

### `getFromUsername()`
Gets a user from Database from its username.

Returns `null` if the user is not found.

#### Parameters

* `string $username`

#### Return type : `?Thor\Framework\Security\DbUser`

<hr>

### `verifyUserPassword()`
Verify if the clear password specified corresponds the user found with the specified public ID.

Returns true if it corresponds, false if not and null if the user is not found.

#### Parameters

* `string $public_id`
* `string $clearPassword`

#### Return type : `?bool`

<hr>

### `getFromPublicId()`
Gets a user from Database from its public ID.

Returns `null` if the user is not found.

#### Parameters

* `string $public_id`

#### Return type : `?Thor\Framework\Security\DbUser`

<hr>

### `getUserCrud()`
Gets the CrudHelper of this manager.

#### Return type : `Thor\Database\PdoTable\CrudHelper`

<hr>


