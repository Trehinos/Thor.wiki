# DatabaseUserProvider `class`

> **Implements** : [ProviderInterface](Thor_Security_Identity_ProviderInterface)  
> **Namespace** : `Thor\Framework\Security\DatabaseUserProvider`

This class provides a way to retrieve a DbUser from DB.

## Public methods

* [__construct](#__construct)()
* [getIdentity](#getIdentity)()

## Public methods

### `__construct()`
#### Parameters

* [CrudHelper](Thor_Database_PdoTable_CrudHelper) `$userCrud`
* string `$usernameField`

<hr>

### `getIdentity()`
#### Parameters

* string `$identifier`

#### Return type : `[DbUser](?Thor_Framework_Security_DbUser)`

<hr>


