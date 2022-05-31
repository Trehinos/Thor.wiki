# HttpSecurity `class`

**Namesepace** : `Thor\Framework\Security\HttpSecurity`

Default HTTP security context.

## Public methods

### function __construct : 


#### Parameters

* Thor\Database\PdoExtension\PdoRequester $requester
* array $firewalls = []

### function getFirewalls : array


### function addFirewall : void


#### Parameters

* Thor\Security\Firewall $firewall

### function getAuthenticator : Thor\Security\Authentication\AuthenticatorInterface


### function getProvider : Thor\Security\Identity\ProviderInterface


### function getCurrentIdentity : ?Thor\Security\Identity\IdentityInterface


### function protect : ?Thor\Http\Response\ResponseInterface


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request


