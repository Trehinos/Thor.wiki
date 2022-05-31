# BaseUser `class`

**Namesepace** : `Thor\Security\Identity\BaseUser`

This implementation of identity provide a simple User with username as identity and a hashed password.

## Public methods

### function __construct()


#### Parameters

* string $username
* string $clearPassword
* array $permissions = []
* array $parameters = []

#### Return type

### function getIdentifier()


#### Return type

string### function setUsername()


#### Parameters

* string $username

#### Return type

void### function isPassword()
Returns true if the specified clear password correspond this user's password.

#### Parameters

* string $clearPassword

#### Return type

bool### function hasPassword()


#### Return type

bool### function hasPermission()


#### Parameters

* string $permission

#### Return type

bool### function addPermission()


#### Parameters

* string $permission

#### Return type

void### function removePermission()


#### Parameters

* string $permission

#### Return type

void### function getPermissions()


#### Return type

array### function setPermissions()


#### Parameters

* array $permissions

#### Return type

void### function setParameter()


#### Parameters

* string $key
* mixed $value

#### Return type

void### function getParameter()


#### Parameters

* string $key

#### Return type

mixed### function getParameters()


#### Return type

array
