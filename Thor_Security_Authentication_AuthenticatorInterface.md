# AuthenticatorInterface `interface`

> **FQN** : `Thor\Security\Authentication\AuthenticatorInterface`  

  Authenticator interface of Thor security contexts.

## Summary

### Public methods

* [authenticate](#authenticate)() :  Authenticate an identity...
* [current](#current)() :  Returns the identifier of the current authenticated identity...
* [quash](#quash)() :  De-authenticate the current authenticated identity...
* [isAuthenticated](#isAuthenticated)() :  Returns true if an identity is currently authenticated...

## Details

### Public methods

#### `authenticate()`
  Authenticate an identity.  
 After the execution of this method, `$this->current()` MUST return `$identity->getIdentifier()`  and `$this->isAuthenticated()` MUST return true.

##### Parameters

* [IdentityInterface](Thor_Security_Identity_IdentityInterface) `$identity`

<hr>

#### `current()`
  Returns the identifier of the current authenticated identity.

##### Return type : `?string`

<hr>

#### `quash()`
  De-authenticate the current authenticated identity.

<hr>

#### `isAuthenticated()`
  Returns true if an identity is currently authenticated.

##### Return type : `bool`

<hr>


