# PasswordHasher `final class`

**Namesepace** : `Thor\Security\PasswordHasher`

A utility class to generate and test hashed passwords.

## Static methods

### function hashPassword()
Hash a password and returns the hash.

#### Parameters

* string $password
* string $algo = "argon2id"
* array $options = []

#### Return type

string### function verify()
Verify if a password correspond a hash.

#### Parameters

* string $password
* string $hash

#### Return type

bool
## Public methods

### function __construct()


#### Parameters

* string $algo = "argon2id"
* array $options = []

#### Return type

### function hashPassword()
Hash a password and returns the hash.

#### Parameters

* string $password
* string $algo = "argon2id"
* array $options = []

#### Return type

string### function verify()
Verify if a password correspond a hash.

#### Parameters

* string $password
* string $hash

#### Return type

bool### function hash()
Hash a password and returns it.

#### Parameters

* string $password

#### Return type

string
