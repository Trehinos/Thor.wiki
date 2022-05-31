# Security `abstract class`

**Namesepace** : `Thor\Security\Security`

Default abstract implementation of a Thor's Security context.

## Public methods

### function __construct : 
Security constructor.

#### Parameters

* Thor\Security\Identity\ProviderInterface $provider
* Thor\Security\Authentication\AuthenticatorInterface $authenticator
* array $firewalls = []

### function getFirewalls : array


### function addFirewall : void


#### Parameters

* Thor\Security\Firewall $firewall

### function getAuthenticator : Thor\Security\Authentication\AuthenticatorInterface


### function getProvider : Thor\Security\Identity\ProviderInterface


### function getCurrentIdentity : ?Thor\Security\Identity\IdentityInterface


### function protect : ?Thor\Http\Response\ResponseInterface
Protect the server from a Request.

Returns null or a redirect response.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request


