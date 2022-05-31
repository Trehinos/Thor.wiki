# Thor\Security\Identity\ProviderInterface  

This interface provides a way to retrieve an Identity from its identifier.





## Methods

| Name | Description |
|------|-------------|
|[getIdentity](#providerinterfacegetidentity)|Gets an Identity.|




### ProviderInterface::getIdentity  

**Description**

```php
public getIdentity (string $identifier)
```

Gets an Identity. 

If no identity is found from the specified identifier, this method MUST return null. 

**Parameters**

* `(string) $identifier`

**Return Values**

`\IdentityInterface|null`




<hr />

