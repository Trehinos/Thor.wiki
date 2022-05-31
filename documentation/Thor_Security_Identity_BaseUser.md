# BaseUser `class`

**Namesepace** : `Thor\Security\Identity\BaseUser`

This implementation of identity provide a simple User with username as identity and a hashed password.

## Public methods

### function __construct : 


#### Parameters

* string $username
* string $clearPassword
* array $permissions = []
* array $parameters = []

### function getIdentifier : string


### function setUsername : void


#### Parameters

* string $username

### function isPassword : bool
Returns true if the specified clear password correspond this user's password.

#### Parameters

* string $clearPassword

### function hasPassword : bool


### function hasPermission : bool


#### Parameters

* string $permission

### function addPermission : void


#### Parameters

* string $permission

### function removePermission : void


#### Parameters

* string $permission

### function getPermissions : array


### function setPermissions : void


#### Parameters

* array $permissions

### function setParameter : void


#### Parameters

* string $key
* mixed $value

### function getParameter : mixed


#### Parameters

* string $key

### function getParameters : array



