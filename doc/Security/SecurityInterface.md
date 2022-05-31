# Thor\Security\SecurityInterface  

Interface of a Security context of Thor.





## Methods

| Name | Description |
|------|-------------|
|[getAuthenticator](#securityinterfacegetauthenticator)|Gets the authenticator of this context.|
|[getCurrentIdentity](#securityinterfacegetcurrentidentity)|Gets the current authenticated identity.|
|[getFirewalls](#securityinterfacegetfirewalls)|Gets the firewalls of the security context.|
|[getProvider](#securityinterfacegetprovider)|Gets the provider of this context.|
|[protect](#securityinterfaceprotect)|Protect the server from a Request.|




### SecurityInterface::getAuthenticator  

**Description**

```php
public getAuthenticator (void)
```

Gets the authenticator of this context. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\AuthenticatorInterface`




<hr />


### SecurityInterface::getCurrentIdentity  

**Description**

```php
public getCurrentIdentity (void)
```

Gets the current authenticated identity. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\IdentityInterface|null`




<hr />


### SecurityInterface::getFirewalls  

**Description**

```php
public getFirewalls (void)
```

Gets the firewalls of the security context. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Firewall[]`




<hr />


### SecurityInterface::getProvider  

**Description**

```php
public getProvider (void)
```

Gets the provider of this context. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\ProviderInterface`




<hr />


### SecurityInterface::protect  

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

