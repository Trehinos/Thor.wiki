# Security `abstract class`

**Namespace** : `Thor\Security\Security`

Default abstract implementation of a Thor's Security context...
## Public methods

* [__construct](#__construct)() : Security constructor...
* [getFirewalls](#getFirewalls)()
* [addFirewall](#addFirewall)()
* [getAuthenticator](#getAuthenticator)()
* [getProvider](#getProvider)()
* [getCurrentIdentity](#getCurrentIdentity)()
* [protect](#protect)() : Protect the server from a Request...

## Public methods

### `__construct()`
Security constructor.

#### Parameters

* `Thor\Security\Identity\ProviderInterface $provider`
* `Thor\Security\Authentication\AuthenticatorInterface $authenticator`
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
Protect the server from a Request.

Returns null or a redirect response.

#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `?Thor\Http\Response\ResponseInterface`

<hr>


