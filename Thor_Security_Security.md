# Security `abstract class`

> **Implements** : [SecurityInterface](Thor_Security_SecurityInterface)  
> **Namespace** : `Thor\Security\Security`

Default abstract implementation of a Thor's Security context.

## Public methods

* [__construct](#__construct)() : Security constructor...
* [getFirewalls](#getFirewalls)() : Gets the firewalls of the security context...
* [addFirewall](#addFirewall)()
* [getAuthenticator](#getAuthenticator)() : Gets the authenticator of this context...
* [getProvider](#getProvider)() : Gets the provider of this context...
* [getCurrentIdentity](#getCurrentIdentity)() : Gets the current authenticated identity...

## Public methods

### `__construct()`
Security constructor.

#### Parameters

* Thor\Security\Identity\ProviderInterface `$provider`
* Thor\Security\Authentication\AuthenticatorInterface `$authenticator`
* array `$firewalls = []`

<hr>

### `getFirewalls()`
Gets the firewalls of the security context.

#### Return type : `array`

<hr>

### `addFirewall()`
#### Parameters

* Thor\Security\Firewall `$firewall`

<hr>

### `getAuthenticator()`
Gets the authenticator of this context.

#### Return type : `Thor\Security\Authentication\AuthenticatorInterface`

<hr>

### `getProvider()`
Gets the provider of this context.

#### Return type : `Thor\Security\Identity\ProviderInterface`

<hr>

### `getCurrentIdentity()`
Gets the current authenticated identity.

#### Return type : `?Thor\Security\Identity\IdentityInterface`

<hr>


