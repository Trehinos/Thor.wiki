# AuthenticatorInterface `interface`

**Namesepace** : `Thor\Security\Authentication\AuthenticatorInterface`

Authenticator interface of Thor security contexts.

## Public methods

* [authenticate](#authenticate)() : Authenticate an identity.  
  After the execution of this method, `$this->current()` MUST return `$identity->getIdentifier()`
and `$this->isAuthenticated()` MUST return true.

* [current](#current)() : Returns the identifier of the current authenticated identity.

* [quash](#quash)() : De-authenticate the current authenticated identity.

* [isAuthenticated](#isAuthenticated)() : Returns true if an identity is currently authenticated.


## Public methods

### `authenticate()`
Authenticate an identity.  
  After the execution of this method, `$this->current()` MUST return `$identity->getIdentifier()`
and `$this->isAuthenticated()` MUST return true.

#### Parameters

* `Thor\Security\Identity\IdentityInterface $identity`

#### Return type : `void`

### `current()`
Returns the identifier of the current authenticated identity.

#### Return type : `?string`

### `quash()`
De-authenticate the current authenticated identity.

#### Return type : `void`

### `isAuthenticated()`
Returns true if an identity is currently authenticated.

#### Return type : `bool`


