# SessionAuthenticator `class`

**Namesepace** : `Thor\Security\Authentication\SessionAuthenticator`

Authenticator interface of Thor security contexts.

## Public methods

* [__construct](#__construct)() : 

* [authenticate](#authenticate)() : 

* [quash](#quash)() : 

* [isAuthenticated](#isAuthenticated)() : 

* [current](#current)() : 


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


