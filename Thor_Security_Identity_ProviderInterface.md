# ProviderInterface `interface`

> **FQN** : `Thor\Security\Identity\ProviderInterface`  

 This interface provides a way to retrieve an Identity from its identifier.

## Public methods

* [getIdentity](#getIdentity)() :  Gets an Identity...

## Public methods

### `getIdentity()`
 Gets an Identity.
  
 If no identity is found from the specified identifier, this method MUST return null.

#### Parameters

* `string` `$identifier`

#### Return type : [IdentityInterface](Thor_Security_Identity_IdentityInterface)

<hr>


