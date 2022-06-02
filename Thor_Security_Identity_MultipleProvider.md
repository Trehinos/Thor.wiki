# MultipleProvider `class`

> **FQN** : `Thor\Security\Identity\MultipleProvider`  
> **Implements** : [ProviderInterface](Thor_Security_Identity_ProviderInterface)  

  Gives a way to look for an Identity in multiple Providers.

## Summary

### Public methods

* [__construct](#__construct)()
* [getIdentity](#getIdentity)() :  Gets an Identity...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `array` `$providers`

<hr>

#### `getIdentity()`
  Gets an Identity.  
 If no identity is found from the specified identifier, this method MUST return null.

##### Parameters

* `string` `$identifier`

##### Return type : [IdentityInterface](Thor_Security_Identity_IdentityInterface)

<hr>


