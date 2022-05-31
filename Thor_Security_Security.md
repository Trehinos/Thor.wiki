# Security `abstract class`

**Namesepace** : `Thor\Security\Security`

Default abstract implementation of a Thor's Security context.

## Public methods

* [__construct](#__construct)() : Security constructor.

* [getFirewalls](#getFirewalls)() : 

* [addFirewall](#addFirewall)() : 

* [getAuthenticator](#getAuthenticator)() : 

* [getProvider](#getProvider)() : 

* [getCurrentIdentity](#getCurrentIdentity)() : 

* [protect](#protect)() : Protect the server from a Request.  
  Returns null or a redirect response.


## Public methods

### `__construct()`
Security constructor.

#### Parameters

* `Thor\Security\Identity\ProviderInterface $provider`
* `Thor\Security\Authentication\AuthenticatorInterface $authenticator`
* `array $firewalls = []`

#### Return type : ``

### `getFirewalls()`


#### Return type : `array`

### `addFirewall()`


#### Parameters

* `Thor\Security\Firewall $firewall`

#### Return type : `void`

### `getAuthenticator()`


#### Return type : `Thor\Security\Authentication\AuthenticatorInterface`

### `getProvider()`


#### Return type : `Thor\Security\Identity\ProviderInterface`

### `getCurrentIdentity()`


#### Return type : `?Thor\Security\Identity\IdentityInterface`

### `protect()`
Protect the server from a Request.  
  Returns null or a redirect response.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `?Thor\Http\Response\ResponseInterface`


