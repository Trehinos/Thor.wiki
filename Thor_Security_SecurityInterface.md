# SecurityInterface `interface`

> **FQN** : `Thor\Security\SecurityInterface`  

  Interface of a Security context of Thor.

## Summary

### Public methods

* [getFirewalls](#getFirewalls)() :  Gets the firewalls of the security context...
* [getAuthenticator](#getAuthenticator)() :  Gets the authenticator of this context...
* [getProvider](#getProvider)() :  Gets the provider of this context...
* [protect](#protect)() :  Protect the server from a Request...
* [getCurrentIdentity](#getCurrentIdentity)() :  Gets the current authenticated identity...

## Details

### Public methods

#### `getFirewalls()`
  Gets the firewalls of the security context.

##### Return type : `array`

<hr>

#### `getAuthenticator()`
  Gets the authenticator of this context.

##### Return type : [AuthenticatorInterface](Thor_Security_Authentication_AuthenticatorInterface)

<hr>

#### `getProvider()`
  Gets the provider of this context.

##### Return type : [ProviderInterface](Thor_Security_Identity_ProviderInterface)

<hr>

#### `protect()`
  Protect the server from a Request.  
 Returns null or a redirect response.

##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `getCurrentIdentity()`
  Gets the current authenticated identity.

##### Return type : [IdentityInterface](Thor_Security_Identity_IdentityInterface)

<hr>


