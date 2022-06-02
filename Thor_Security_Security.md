# Security `abstract class`

> **FQN** : `Thor\Security\Security`  
> **Implements** : [SecurityInterface](Thor_Security_SecurityInterface)  

  Default abstract implementation of a Thor's Security context.

## Summary

### Public methods

* [__construct](#__construct)() :  Security constructor...
* [getFirewalls](#getFirewalls)() :  Gets the firewalls of the security context...
* [addFirewall](#addFirewall)()
* [getAuthenticator](#getAuthenticator)() :  Gets the authenticator of this context...
* [getProvider](#getProvider)() :  Gets the provider of this context...
* [getCurrentIdentity](#getCurrentIdentity)() :  Gets the current authenticated identity...

## Details

### Public methods

#### `__construct()`
  Security constructor.

##### Parameters

* [ProviderInterface](Thor_Security_Identity_ProviderInterface) `$provider`
* [AuthenticatorInterface](Thor_Security_Authentication_AuthenticatorInterface) `$authenticator`
* `array` `$firewalls = []`

<hr>

#### `getFirewalls()`
  Gets the firewalls of the security context.

##### Return type : `array`

<hr>

#### `addFirewall()`
##### Parameters

* [Firewall](Thor_Security_Firewall) `$firewall`

<hr>

#### `getAuthenticator()`
  Gets the authenticator of this context.

##### Return type : [AuthenticatorInterface](Thor_Security_Authentication_AuthenticatorInterface)

<hr>

#### `getProvider()`
  Gets the provider of this context.

##### Return type : [ProviderInterface](Thor_Security_Identity_ProviderInterface)

<hr>

#### `getCurrentIdentity()`
  Gets the current authenticated identity.

##### Return type : [IdentityInterface](Thor_Security_Identity_IdentityInterface)

<hr>


