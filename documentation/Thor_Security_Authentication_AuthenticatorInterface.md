# AuthenticatorInterface `interface`

**Namesepace** : `Thor\Security\Authentication\AuthenticatorInterface`

Authenticator interface of Thor security contexts.

## Public methods

### function authenticate : void
Authenticate an identity.

After the execution of this method, `$this->current()` MUST return `$identity->getIdentifier()`
and `$this->isAuthenticated()` MUST return true.

#### Parameters

* Thor\Security\Identity\IdentityInterface $identity

### function current : ?string
Returns the identifier of the current authenticated identity.

### function quash : void
De-authenticate the current authenticated identity.

### function isAuthenticated : bool
Returns true if an identity is currently authenticated.


