# DatabaseUserProvider `class`

> **FQN** : `Thor\Framework\Security\DatabaseUserProvider`  
> **Implements** : [ProviderInterface](Thor_Security_Identity_ProviderInterface)  

  This class provides a way to retrieve a DbUser from DB.

## Summary

### Public methods

* [__construct](#__construct)()
* [getIdentity](#getIdentity)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* [CrudHelper](Thor_Database_PdoTable_CrudHelper) `$userCrud`
* `string` `$usernameField`

<hr>

#### `getIdentity()`
##### Parameters

* `string` `$identifier`

##### Return type : [DbUser](Thor_Framework_Security_DbUser)

<hr>


