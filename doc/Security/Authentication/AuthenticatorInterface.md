# Thor\Security\Authentication\AuthenticatorInterface  

Authenticator interface of Thor security contexts.





## Methods

| Name | Description |
|------|-------------|
|[authenticate](#authenticatorinterfaceauthenticate)|Authenticate an identity.|
|[current](#authenticatorinterfacecurrent)|Returns the identifier of the current authenticated identity.|
|[isAuthenticated](#authenticatorinterfaceisauthenticated)|Returns true if an identity is currently authenticated.|
|[quash](#authenticatorinterfacequash)|De-authenticate the current authenticated identity.|




### AuthenticatorInterface::authenticate  

**Description**

```php
public authenticate (\IdentityInterface $identity)
```

Authenticate an identity. 

After the execution of this method, `$this->current()` MUST return `$identity->getIdentifier()`  
and `$this->isAuthenticated()` MUST return true. 

**Parameters**

* `(\IdentityInterface) $identity`

**Return Values**

`void`




<hr />


### AuthenticatorInterface::current  

**Description**

```php
public current (void)
```

Returns the identifier of the current authenticated identity. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string|null`




<hr />


### AuthenticatorInterface::isAuthenticated  

**Description**

```php
public isAuthenticated (void)
```

Returns true if an identity is currently authenticated. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### AuthenticatorInterface::quash  

**Description**

```php
public quash (void)
```

De-authenticate the current authenticated identity. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`




<hr />

