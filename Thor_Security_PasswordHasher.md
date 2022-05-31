# PasswordHasher `final class`

**Namespace** : `Thor\Security\PasswordHasher`

A utility class to generate and test hashed passwords...
## Static methods

* [hashPassword](#hashPassword)() : Hash a password and returns the hash...
* [verify](#verify)() : Verify if a password correspond a hash...

## Public methods

* [__construct](#__construct)()
* [hashPassword](#hashPassword)() : Hash a password and returns the hash...
* [verify](#verify)() : Verify if a password correspond a hash...
* [hash](#hash)() : Hash a password and returns it...

## Static methods

### `hashPassword()`
Hash a password and returns the hash.

#### Parameters

* `string $password`
* `string $algo = "argon2id"`
* `array $options = []`

#### Return type : `string`

<hr>

### `verify()`
Verify if a password correspond a hash.

#### Parameters

* `string $password`
* `string $hash`

#### Return type : `bool`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `string $algo = "argon2id"`
* `array $options = []`

<hr>

### `hashPassword()`
Hash a password and returns the hash.

#### Parameters

* `string $password`
* `string $algo = "argon2id"`
* `array $options = []`

#### Return type : `string`

<hr>

### `verify()`
Verify if a password correspond a hash.

#### Parameters

* `string $password`
* `string $hash`

#### Return type : `bool`

<hr>

### `hash()`
Hash a password and returns it.

#### Parameters

* `string $password`

#### Return type : `string`

<hr>


