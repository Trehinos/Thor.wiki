# PasswordHasher `final class`

> **FQN** : `Thor\Security\PasswordHasher`  

  A utility class to generate and test hashed passwords.

## Summary

### Static methods

* [hashPassword](#hashPassword)() :  Hash a password and returns the hash...
* [verify](#verify)() :  Verify if a password correspond a hash...

### Public methods

* [__construct](#__construct)()
* [hash](#hash)() :  Hash a password and returns it...

## Details

### Static methods

#### `hashPassword()`
  Hash a password and returns the hash.

##### Parameters

* `string` `$password`
* `string` `$algo = "argon2id"`
* `array` `$options = []`

##### Return type : `string`

<hr>

#### `verify()`
  Verify if a password correspond a hash.

##### Parameters

* `string` `$password`
* `string` `$hash`

##### Return type : `bool`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* `string` `$algo = "argon2id"`
* `array` `$options = []`

<hr>

#### `hash()`
  Hash a password and returns it.

##### Parameters

* `string` `$password`

##### Return type : `string`

<hr>


