# SecurityInterface `interface`

**Namesepace** : `Thor\Security\SecurityInterface`

Interface of a Security context of Thor.

## Public methods

### function getFirewalls : array
Gets the firewalls of the security context.

### function getAuthenticator : Thor\Security\Authentication\AuthenticatorInterface
Gets the authenticator of this context.

### function getProvider : Thor\Security\Identity\ProviderInterface
Gets the provider of this context.

### function protect : ?Thor\Http\Response\ResponseInterface
Protect the server from a Request.

Returns null or a redirect response.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

### function getCurrentIdentity : ?Thor\Security\Identity\IdentityInterface
Gets the current authenticated identity.


