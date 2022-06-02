# BaseUser `class`

> **FQN** : `Thor\Security\Identity\BaseUser`  
> **Implements** : [IdentityInterface](Thor_Security_Identity_IdentityInterface), [HasPassword](Thor_Security_Identity_HasPassword), [HasPermissions](Thor_Security_Authorization_HasPermissions), [HasParameters](Thor_Security_Identity_HasParameters)  

  This implementation of identity provide a simple User with username as identity and a hashed password.

## Summary

### Public methods

* [__construct](#__construct)()
* [getIdentifier](#getIdentifier)() :  Gets this identity identifier (a unique string identifying this identity)...
* [setUsername](#setUsername)()
* [isPassword](#isPassword)() :  Returns true if the specified clear password correspond this user's passwo...
* [hasPassword](#hasPassword)()
* [hasPermission](#hasPermission)()
* [addPermission](#addPermission)()
* [removePermission](#removePermission)()
* [getPermissions](#getPermissions)()
* [setPermissions](#setPermissions)()
* [setParameter](#setParameter)()
* [getParameter](#getParameter)()
* [getParameters](#getParameters)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$username`
* `string` `$clearPassword`
* `array` `$permissions = []`
* `array` `$parameters = []`

<hr>

#### `getIdentifier()`
  Gets this identity identifier (a unique string identifying this identity).

##### Return type : `string`

<hr>

#### `setUsername()`
##### Parameters

* `string` `$username`

<hr>

#### `isPassword()`
  Returns true if the specified clear password correspond this user's password.

##### Parameters

* `string` `$clearPassword`

##### Return type : `bool`

<hr>

#### `hasPassword()`
##### Return type : `bool`

<hr>

#### `hasPermission()`
##### Parameters

* `string` `$permission`

##### Return type : `bool`

<hr>

#### `addPermission()`
##### Parameters

* `string` `$permission`

<hr>

#### `removePermission()`
##### Parameters

* `string` `$permission`

<hr>

#### `getPermissions()`
##### Return type : `array`

<hr>

#### `setPermissions()`
##### Parameters

* `array` `$permissions`

<hr>

#### `setParameter()`
##### Parameters

* `string` `$key`
* `mixed` `$value`

<hr>

#### `getParameter()`
##### Parameters

* `string` `$key`

##### Return type : `mixed`

<hr>

#### `getParameters()`
##### Return type : `array`

<hr>


