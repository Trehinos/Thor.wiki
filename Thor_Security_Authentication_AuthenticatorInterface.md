# AuthenticatorInterface `interface`

**Namesepace** : `Thor\Security\Authentication\AuthenticatorInterface`

Authenticator interface of Thor security contexts.

## Public methods

### function authenticate()
Authenticate an identity.

After the execution of this method, `$this->current()` MUST return `$identity->getIdentifier()`
and `$this->isAuthenticated()` MUST return true.

#### Parameters

* Thor\Security\Identity\IdentityInterface $identity

#### Return type

void### function current()
Returns the identifier of the current authenticated identity.

#### Return type

?string### function quash()
De-authenticate the current authenticated identity.

#### Return type

void### function isAuthenticated()
Returns true if an identity is currently authenticated.

#### Return type

bool
