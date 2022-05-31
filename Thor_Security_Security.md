# Security `abstract class`

**Namesepace** : `Thor\Security\Security`

Default abstract implementation of a Thor's Security context.

## Public methods

### function __construct()
Security constructor.

#### Parameters

* Thor\Security\Identity\ProviderInterface $provider
* Thor\Security\Authentication\AuthenticatorInterface $authenticator
* array $firewalls = []

#### Return type

### function getFirewalls()


#### Return type

array### function addFirewall()


#### Parameters

* Thor\Security\Firewall $firewall

#### Return type

void### function getAuthenticator()


#### Return type

Thor\Security\Authentication\AuthenticatorInterface### function getProvider()


#### Return type

Thor\Security\Identity\ProviderInterface### function getCurrentIdentity()


#### Return type

?Thor\Security\Identity\IdentityInterface### function protect()
Protect the server from a Request.

Returns null or a redirect response.

#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

#### Return type

?Thor\Http\Response\ResponseInterface
