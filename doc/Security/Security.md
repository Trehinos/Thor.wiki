# Thor\Security\Security  

Default abstract implementation of a Thor's Security context.

## Implements:
Thor\Security\SecurityInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#security__construct)|Security constructor.|
|[addFirewall](#securityaddfirewall)||
|[getAuthenticator](#securitygetauthenticator)||
|[getCurrentIdentity](#securitygetcurrentidentity)||
|[getFirewalls](#securitygetfirewalls)||
|[getProvider](#securitygetprovider)||
|[protect](#securityprotect)|Protect the server from a Request.|




### Security::__construct  

**Description**

```php
public __construct (\ProviderInterface $provider, \AuthenticatorInterface $authenticator, \Firewall[] $firewalls)
```

Security constructor. 

 

**Parameters**

* `(\ProviderInterface) $provider`
* `(\AuthenticatorInterface) $authenticator`
* `(\Firewall[]) $firewalls`

**Return Values**

`void`


<hr />


### Security::addFirewall  

**Description**

```php
 addFirewall (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Security::getAuthenticator  

**Description**

```php
 getAuthenticator (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Security::getCurrentIdentity  

**Description**

```php
 getCurrentIdentity (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Security::getFirewalls  

**Description**

```php
 getFirewalls (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Security::getProvider  

**Description**

```php
 getProvider (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Security::protect  

**Description**

```php
public protect (\ServerRequestInterface $request)
```

Protect the server from a Request. 

Returns null or a redirect response. 

**Parameters**

* `(\ServerRequestInterface) $request`

**Return Values**

`\ResponseInterface|null`




<hr />

