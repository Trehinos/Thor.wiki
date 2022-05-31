# HttpSecurity `class`

**Namesepace** : `Thor\Framework\Security\HttpSecurity`

Default HTTP security context.

## Public methods

* [__construct](#__construct)() : 

* [getFirewalls](#getFirewalls)() : 

* [addFirewall](#addFirewall)() : 

* [getAuthenticator](#getAuthenticator)() : 

* [getProvider](#getProvider)() : 

* [getCurrentIdentity](#getCurrentIdentity)() : 

* [protect](#protect)() : 


## Public methods

### `__construct()`


#### Parameters

* `Thor\Database\PdoExtension\PdoRequester $requester`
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


#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `?Thor\Http\Response\ResponseInterface`


