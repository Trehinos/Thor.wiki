# Thor\Framework\Managers\UserManager  

User manager class.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#usermanager__construct)||
|[createUser](#usermanagercreateuser)|Creates a user with specified username and password and returns public ID.|
|[deleteOne](#usermanagerdeleteone)|Deletes a user from its public ID.|
|[generatePassword](#usermanagergeneratepassword)|Generates a random password.|
|[getFromPublicId](#usermanagergetfrompublicid)|Gets a user from Database from its public ID.|
|[getFromUsername](#usermanagergetfromusername)|Gets a user from Database from its username.|
|[getLanguages](#usermanagergetlanguages)||
|[getPermissionLabelsFunction](#usermanagergetpermissionlabelsfunction)||
|[getPermissions](#usermanagergetpermissions)||
|[getUserCrud](#usermanagergetusercrud)|Gets the CrudHelper of this manager.|
|[setPassword](#usermanagersetpassword)|Sets the password of an existing user identified by the specified public ID.|
|[updateUser](#usermanagerupdateuser)|Updates a user in the database from its public ID.|
|[verifyUserPassword](#usermanagerverifyuserpassword)|Verify if the clear password specified corresponds the user found with the specified public ID.|




### UserManager::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UserManager::createUser  

**Description**

```php
public createUser (string $username, string $clearPassword, array $permissions)
```

Creates a user with specified username and password and returns public ID. 

 

**Parameters**

* `(string) $username`
* `(string) $clearPassword`
* `(array) $permissions`

**Return Values**

`string`

> public_id


**Throws Exceptions**


`\Exception`


<hr />


### UserManager::deleteOne  

**Description**

```php
public deleteOne (string $public_id)
```

Deletes a user from its public ID. 

Returns `false` if the query fail or the user has not been persisted yet. 

**Parameters**

* `(string) $public_id`

**Return Values**

`bool`




<hr />


### UserManager::generatePassword  

**Description**

```php
public static generatePassword (int $size)
```

Generates a random password. 

 

**Parameters**

* `(int) $size`
: (default 16)  

**Return Values**

`string`




**Throws Exceptions**


`\Exception`


<hr />


### UserManager::getFromPublicId  

**Description**

```php
public getFromPublicId (string $public_id)
```

Gets a user from Database from its public ID. 

Returns `null` if the user is not found. 

**Parameters**

* `(string) $public_id`

**Return Values**

`\DbUser|null`




<hr />


### UserManager::getFromUsername  

**Description**

```php
public getFromUsername (string $username)
```

Gets a user from Database from its username. 

Returns `null` if the user is not found. 

**Parameters**

* `(string) $username`

**Return Values**

`\DbUser|null`




<hr />


### UserManager::getLanguages  

**Description**

```php
 getLanguages (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UserManager::getPermissionLabelsFunction  

**Description**

```php
 getPermissionLabelsFunction (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UserManager::getPermissions  

**Description**

```php
 getPermissions (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UserManager::getUserCrud  

**Description**

```php
public getUserCrud (void)
```

Gets the CrudHelper of this manager. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\CrudHelper<\DbUser>`




<hr />


### UserManager::setPassword  

**Description**

```php
public setPassword (string $public_id, string $password)
```

Sets the password of an existing user identified by the specified public ID. 

Returns `false` if the query fail or the user has not been persisted yet. 

**Parameters**

* `(string) $public_id`
* `(string) $password`

**Return Values**

`bool`




<hr />


### UserManager::updateUser  

**Description**

```php
public updateUser (string $public_id, string|null $username, array|null $permissions)
```

Updates a user in the database from its public ID. 

Returns `false` if the query fail or the user has not been persisted yet. 

**Parameters**

* `(string) $public_id`
* `(string|null) $username`
* `(array|null) $permissions`

**Return Values**

`bool`




<hr />


### UserManager::verifyUserPassword  

**Description**

```php
public verifyUserPassword (string $public_id, string $clearPassword)
```

Verify if the clear password specified corresponds the user found with the specified public ID. 

Returns true if it corresponds, false if not and null if the user is not found. 

**Parameters**

* `(string) $public_id`
* `(string) $clearPassword`

**Return Values**

`bool|null`




<hr />

