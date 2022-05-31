# HttpSecurity `class`

**Namesepace** : `Thor\Framework\Security\HttpSecurity`

Default HTTP security context.

## Public methods

### function __construct()


#### Parameters

* Thor\Database\PdoExtension\PdoRequester $requester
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


#### Parameters

* Thor\Http\Request\ServerRequestInterface $request

#### Return type

?Thor\Http\Response\ResponseInterface
