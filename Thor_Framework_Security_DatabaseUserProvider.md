# DatabaseUserProvider `class`

**Namespace** : `Thor\Framework\Security\DatabaseUserProvider`

This class provides a way to retrieve a DbUser from DB.

## Public methods

* [__construct](#__construct)()1
* [getIdentity](#getIdentity)()1

## Public methods

### `__construct()`
#### Parameters

* `Thor\Database\PdoTable\CrudHelper $userCrud`
* `string $usernameField`

#### Return type : ``

### `getIdentity()`
#### Parameters

* `string $identifier`

#### Return type : `?Thor\Framework\Security\DbUser`


