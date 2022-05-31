# PasswordHasher `final class`

**Namesepace** : `Thor\Security\PasswordHasher`

A utility class to generate and test hashed passwords.

## Static methods

### function hashPassword : string
Hash a password and returns the hash.

#### Parameters

* string $password
* string $algo = "argon2id"
* array $options = []

### function verify : bool
Verify if a password correspond a hash.

#### Parameters

* string $password
* string $hash


## Public methods

### function __construct : 


#### Parameters

* string $algo = "argon2id"
* array $options = []

### function hashPassword : string
Hash a password and returns the hash.

#### Parameters

* string $password
* string $algo = "argon2id"
* array $options = []

### function verify : bool
Verify if a password correspond a hash.

#### Parameters

* string $password
* string $hash

### function hash : string
Hash a password and returns it.

#### Parameters

* string $password


