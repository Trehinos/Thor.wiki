# Thor\Security\PasswordHasher  

A utility class to generate and test hashed passwords.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#passwordhasher__construct)||
|[hash](#passwordhasherhash)|Hash a password and returns it.|
|[hashPassword](#passwordhasherhashpassword)|Hash a password and returns the hash.|
|[verify](#passwordhasherverify)|Verify if a password correspond a hash.|




### PasswordHasher::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PasswordHasher::hash  

**Description**

```php
public hash (string $password)
```

Hash a password and returns it. 

 

**Parameters**

* `(string) $password`

**Return Values**

`string`




<hr />


### PasswordHasher::hashPassword  

**Description**

```php
public static hashPassword (string $password, string $algo, array $options)
```

Hash a password and returns the hash. 

 

**Parameters**

* `(string) $password`
* `(string) $algo`
* `(array) $options`

**Return Values**

`string`




<hr />


### PasswordHasher::verify  

**Description**

```php
public static verify (string $password, string $hash)
```

Verify if a password correspond a hash. 

 

**Parameters**

* `(string) $password`
* `(string) $hash`

**Return Values**

`bool`




<hr />

