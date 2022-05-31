# SecurityInterface `interface`

**Namesepace** : `Thor\Security\SecurityInterface`

Interface of a Security context of Thor.

## Public methods

### function getFirewalls()
Gets the firewalls of the security context.

#### Return type

array### function getAuthenticator()
Gets the authenticator of this context.

#### Return type

Thor\Security\Authentication\AuthenticatorInterface### function getProvider()
Gets the provider of this context.

#### Return type

Thor\Security\Identity\ProviderInterface### function protect()
Protect the server from a Request.

Returns null or a redirect response.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

#### Return type

?Thor\Http\Response\ResponseInterface### function getCurrentIdentity()
Gets the current authenticated identity.

#### Return type

?Thor\Security\Identity\IdentityInterface
