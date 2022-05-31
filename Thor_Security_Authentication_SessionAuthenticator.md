# SessionAuthenticator `class`

**Namesepace** : `Thor\Security\Authentication\SessionAuthenticator`

Authenticator interface of Thor security contexts.

## Public methods

### function __construct()


#### Parameters

* string $key = "identity"

#### Return type

### function authenticate()


#### Parameters

* Thor\Security\Identity\IdentityInterface $identity

#### Return type

void### function quash()


#### Return type

void### function isAuthenticated()


#### Return type

bool### function current()


#### Return type

?string
