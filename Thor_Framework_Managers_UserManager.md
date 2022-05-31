# UserManager `final class`

**Namesepace** : `Thor\Framework\Managers\UserManager`

User manager class.

## Static methods

### function generatePassword()
Generates a random password.

#### Parameters

* int $size = 16

#### Return type

string### function getPermissions()


#### Return type

array### function getPermissionLabelsFunction()


#### Return type

callable### function getLanguages()


#### Return type

array
## Public methods

### function __construct()


#### Parameters

* Thor\Database\PdoTable\CrudHelper $userCrud

#### Return type

### function generatePassword()
Generates a random password.

#### Parameters

* int $size = 16

#### Return type

string### function getPermissions()


#### Return type

array### function getPermissionLabelsFunction()


#### Return type

callable### function getLanguages()


#### Return type

array### function createUser()
Creates a user with specified username and password and returns public ID.

#### Parameters

* string $username
* string $clearPassword
* array $permissions = []

#### Return type

string### function updateUser()
Updates a user in the database from its public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* string $public_id
* ?string $username = null
* ?array $permissions = null

#### Return type

bool### function setPassword()
Sets the password of an existing user identified by the specified public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* string $public_id
* string $password

#### Return type

bool### function deleteOne()
Deletes a user from its public ID.

Returns `false` if the query fail or the user has not been persisted yet.

#### Parameters

* string $public_id

#### Return type

bool### function getFromUsername()
Gets a user from Database from its username.

Returns `null` if the user is not found.

#### Parameters

* string $username

#### Return type

?Thor\Framework\Security\DbUser### function verifyUserPassword()
Verify if the clear password specified corresponds the user found with the specified public ID.

Returns true if it corresponds, false if not and null if the user is not found.

#### Parameters

* string $public_id
* string $clearPassword

#### Return type

?bool### function getFromPublicId()
Gets a user from Database from its public ID.

Returns `null` if the user is not found.

#### Parameters

* string $public_id

#### Return type

?Thor\Framework\Security\DbUser### function getUserCrud()
Gets the CrudHelper of this manager.

#### Return type

Thor\Database\PdoTable\CrudHelper
