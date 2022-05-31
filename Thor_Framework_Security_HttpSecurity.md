# HttpSecurity `class`

**Namespace** : `Thor\Framework\Security\HttpSecurity`

Default HTTP security context...
## Public methods

* [__construct](#__construct)()
* [getFirewalls](#getFirewalls)()
* [addFirewall](#addFirewall)()
* [getAuthenticator](#getAuthenticator)()
* [getProvider](#getProvider)()
* [getCurrentIdentity](#getCurrentIdentity)()
* [protect](#protect)()

## Public methods

### `__construct()`
#### Parameters

* `Thor\Database\PdoExtension\PdoRequester $requester`
* `array $firewalls = []`

<hr>

### `getFirewalls()`
#### Return type : `array`

<hr>

### `addFirewall()`
#### Parameters

* `Thor\Security\Firewall $firewall`

<hr>

### `getAuthenticator()`
#### Return type : `Thor\Security\Authentication\AuthenticatorInterface`

<hr>

### `getProvider()`
#### Return type : `Thor\Security\Identity\ProviderInterface`

<hr>

### `getCurrentIdentity()`
#### Return type : `?Thor\Security\Identity\IdentityInterface`

<hr>

### `protect()`
#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `?Thor\Http\Response\ResponseInterface`

<hr>


