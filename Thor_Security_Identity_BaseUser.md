# BaseUser `class`

**Namespace** : `Thor\Security\Identity\BaseUser`

This implementation of identity provide a simple User with username as identity and a hashed password.

## Public methods

* [__construct](#__construct)()
* [getIdentifier](#getIdentifier)()
* [setUsername](#setUsername)()
* [isPassword](#isPassword)() : Returns true if the specified clear password correspond this user's password.
* [hasPassword](#hasPassword)()
* [hasPermission](#hasPermission)()
* [addPermission](#addPermission)()
* [removePermission](#removePermission)()
* [getPermissions](#getPermissions)()
* [setPermissions](#setPermissions)()
* [setParameter](#setParameter)()
* [getParameter](#getParameter)()
* [getParameters](#getParameters)()

## Public methods

### `__construct()`
#### Parameters

* `string $username`
* `string $clearPassword`
* `array $permissions = []`
* `array $parameters = []`

### `getIdentifier()`
#### Return type : `string`

### `setUsername()`
#### Parameters

* `string $username`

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

### `removePermission()`
#### Parameters

* `string $permission`

### `getPermissions()`
#### Return type : `array`

### `setPermissions()`
#### Parameters

* `array $permissions`

### `setParameter()`
#### Parameters

* `string $key`
* `mixed $value`

### `getParameter()`
#### Parameters

* `string $key`

#### Return type : `mixed`

### `getParameters()`
#### Return type : `array`


