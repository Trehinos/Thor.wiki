# UserManager `final class`

**Namesepace** : `Thor\Framework\Managers\UserManager`

User manager class.

## Static methods

### function generatePassword : string
Generates a random password.

#### Parameters

* int $size = 16

### function getPermissions : array


### function getPermissionLabelsFunction : callable


### function getLanguages : array



## Public methods

### function __construct : 


#### Parameters

* Thor\Database\PdoTable\CrudHelper $userCrud

### function generatePassword : string
Generates a random password.

#### Parameters

* int $size = 16

### function getPermissions : array


### function getPermissionLabelsFunction : callable


### function getLanguages : array


### function createUser : string
Creates a user with specified username and password and returns public ID.

#### Parameters

* string $username
* string $clearPassword
* array $permissions = []

### function updateUser : bool
Updates a user in the database from its public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* string $public_id
* ?string $username = null
* ?array $permissions = null

### function setPassword : bool
Sets the password of an existing user identified by the specified public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* string $public_id
* string $password

### function deleteOne : bool
Deletes a user from its public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* string $public_id

### function getFromUsername : ?Thor\Framework\Security\DbUser
Gets a user from Database from its username.

Returns `null` if the user is not found.

#### Parameters

* string $username

### function verifyUserPassword : ?bool
Verify if the clear password specified corresponds the user found with the specified public ID.

Returns true if it corresponds, false if not and null if the user is not found.

#### Parameters

* string $public_id
* string $clearPassword

### function getFromPublicId : ?Thor\Framework\Security\DbUser
Gets a user from Database from its public ID.

Returns `null` if the user is not found.

#### Parameters

* string $public_id

### function getUserCrud : Thor\Database\PdoTable\CrudHelper
Gets the CrudHelper of this manager.


