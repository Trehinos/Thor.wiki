# SecurityInterface `interface`

> **Namespace** : `Thor\Security\SecurityInterface`

Interface of a Security context of Thor.

## Public methods

* [getFirewalls](#getFirewalls)() : Gets the firewalls of the security context...
* [getAuthenticator](#getAuthenticator)() : Gets the authenticator of this context...
* [getProvider](#getProvider)() : Gets the provider of this context...
* [protect](#protect)() : Protect the server from a Request...
* [getCurrentIdentity](#getCurrentIdentity)() : Gets the current authenticated identity...

## Public methods

### `getFirewalls()`
Gets the firewalls of the security context.

#### Return type : `array`

<hr>

### `getAuthenticator()`
Gets the authenticator of this context.

#### Return type : `Thor\Security\Authentication\AuthenticatorInterface`

<hr>

### `getProvider()`
Gets the provider of this context.

#### Return type : `Thor\Security\Identity\ProviderInterface`

<hr>

### `protect()`
Protect the server from a Request.

Returns null or a redirect response.

#### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

#### Return type : `?Thor\Http\Response\ResponseInterface`

<hr>

### `getCurrentIdentity()`
Gets the current authenticated identity.

#### Return type : `?Thor\Security\Identity\IdentityInterface`

<hr>


