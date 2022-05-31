# SessionAuthenticator `class`

**Namespace** : `Thor\Security\Authentication\SessionAuthenticator`

Authenticator interface of Thor security contexts.

## Public methods

* [__construct](#__construct)()1
* [authenticate](#authenticate)()1
* [quash](#quash)()1
* [isAuthenticated](#isAuthenticated)()1
* [current](#current)()1

## Public methods

### `__construct()`
#### Parameters

* `string $key = "identity"`

#### Return type : ``

### `authenticate()`
#### Parameters

* `Thor\Security\Identity\IdentityInterface $identity`

#### Return type : `void`

### `quash()`
#### Return type : `void`

### `isAuthenticated()`
#### Return type : `bool`

### `current()`
#### Return type : `?string`


