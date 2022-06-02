# SessionAuthenticator `class`

> **FQN** : `Thor\Security\Authentication\SessionAuthenticator`  
> **Implements** : [AuthenticatorInterface](Thor_Security_Authentication_AuthenticatorInterface)  

  Authenticator interface of Thor security contexts.

## Summary

### Public methods

* [__construct](#__construct)()
* [authenticate](#authenticate)() :  Authenticate an identity...
* [quash](#quash)() :  De-authenticate the current authenticated identity...
* [isAuthenticated](#isAuthenticated)() :  Returns true if an identity is currently authenticated...
* [current](#current)() :  Returns the identifier of the current authenticated identity...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$key = "identity"`

<hr>

#### `authenticate()`
  Authenticate an identity.  
 After the execution of this method, `$this->current()` MUST return `$identity->getIdentifier()`  and `$this->isAuthenticated()` MUST return true.

##### Parameters

* [IdentityInterface](Thor_Security_Identity_IdentityInterface) `$identity`

<hr>

#### `quash()`
  De-authenticate the current authenticated identity.

<hr>

#### `isAuthenticated()`
  Returns true if an identity is currently authenticated.

##### Return type : `bool`

<hr>

#### `current()`
  Returns the identifier of the current authenticated identity.

##### Return type : `?string`

<hr>


