# Thor\Security\Identity\HasPassword  







## Methods

| Name | Description |
|------|-------------|
|[hasPassword](#haspasswordhaspassword)|Return true if this identity has a password.|
|[isPassword](#haspasswordispassword)|Returns true if the specified clear password correspond this identity's password.|




### HasPassword::hasPassword  

**Description**

```php
public hasPassword (void)
```

Return true if this identity has a password. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### HasPassword::isPassword  

**Description**

```php
public isPassword (string $clearPassword)
```

Returns true if the specified clear password correspond this identity's password. 

If hasPassword() === false, this method MUST return true. 

**Parameters**

* `(string) $clearPassword`

**Return Values**

`bool`




<hr />

