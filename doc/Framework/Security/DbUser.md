# Thor\Framework\Security\DbUser  

This extension of BaseUser gives a way to have an Identity stored in DB.

## Implements:
Thor\Security\Identity\IdentityInterface, Thor\Security\Identity\HasPassword, Thor\Security\Authorization\HasPermissions, Thor\Security\Identity\HasParameters, Thor\Database\PdoTable\PdoTable\PdoRowInterface, Thor\Database\PdoTable\HasPublicId

## Extend:

Thor\Security\Identity\BaseUser

## Methods

| Name | Description |
|------|-------------|
|[fromPdoArray](#dbuserfrompdoarray)|This method hydrates the object from the $pdoArray array.|
|[generatePublicId](#dbusergeneratepublicid)|Generates a new GUID formatted public_id.|
|[getFormerPrimary](#dbusergetformerprimary)||
|[getIndexes](#dbusergetindexes)||
|[getPdoColumnsDefinitions](#dbusergetpdocolumnsdefinitions)||
|[getPdoTable](#dbusergetpdotable)|Gets the PdoTable representing the table information of this PdoRowInterface.|
|[getPrimary](#dbusergetprimary)||
|[getPrimaryKeys](#dbusergetprimarykeys)||
|[getPrimaryString](#dbusergetprimarystring)||
|[getPublicId](#dbusergetpublicid)|Gets the public_id of this class.|
|[getTableAttributes](#dbusergettableattributes)|Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.|
|[reset](#dbuserreset)|Sets the PdoRowTrait SQL table row primary key  as synced with the DB|
|[setPrimary](#dbusersetprimary)|Sets primary key(s).|
|[setPwdHashFrom](#dbusersetpwdhashfrom)||
|[toPdoArray](#dbusertopdoarray)||

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\security\identity\baseuser.__construct.php) | - |
| [addPermission](https://secure.php.net/manual/en/thor\security\identity\baseuser.addpermission.php) | - |
| [getIdentifier](https://secure.php.net/manual/en/thor\security\identity\baseuser.getidentifier.php) | - |
| [getParameter](https://secure.php.net/manual/en/thor\security\identity\baseuser.getparameter.php) | - |
| [getParameters](https://secure.php.net/manual/en/thor\security\identity\baseuser.getparameters.php) | - |
| [getPermissions](https://secure.php.net/manual/en/thor\security\identity\baseuser.getpermissions.php) | - |
| [hasPassword](https://secure.php.net/manual/en/thor\security\identity\baseuser.haspassword.php) | - |
| [hasPermission](https://secure.php.net/manual/en/thor\security\identity\baseuser.haspermission.php) | - |
|isPassword|Returns true if the specified clear password correspond this user's password.|
| [removePermission](https://secure.php.net/manual/en/thor\security\identity\baseuser.removepermission.php) | - |
| [setParameter](https://secure.php.net/manual/en/thor\security\identity\baseuser.setparameter.php) | - |
| [setPermissions](https://secure.php.net/manual/en/thor\security\identity\baseuser.setpermissions.php) | - |
| [setUsername](https://secure.php.net/manual/en/thor\security\identity\baseuser.setusername.php) | - |



### DbUser::fromPdoArray  

**Description**

```php
public fromPdoArray (void)
```

This method hydrates the object from the $pdoArray array. 

If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\ReflectionException`


<hr />


### DbUser::generatePublicId  

**Description**

```php
public generatePublicId (void)
```

Generates a new GUID formatted public_id. 

. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Exception`


<hr />


### DbUser::getFormerPrimary  

**Description**

```php
 getFormerPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::getIndexes  

**Description**

```php
 getIndexes (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::getPdoColumnsDefinitions  

**Description**

```php
 getPdoColumnsDefinitions (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::getPdoTable  

**Description**

```php
final public static getPdoTable (void)
```

Gets the PdoTable representing the table information of this PdoRowInterface. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\ReflectionException`


<hr />


### DbUser::getPrimary  

**Description**

```php
 getPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::getPrimaryKeys  

**Description**

```php
 getPrimaryKeys (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::getPrimaryString  

**Description**

```php
 getPrimaryString (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::getPublicId  

**Description**

```php
final public getPublicId (void)
```

Gets the public_id of this class. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Exception`


<hr />


### DbUser::getTableAttributes  

**Description**

```php
public static getTableAttributes (void)
```

Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\ReflectionException`


<hr />


### DbUser::reset  

**Description**

```php
final public reset (void)
```

Sets the PdoRowTrait SQL table row primary key  as synced with the DB 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::setPrimary  

**Description**

```php
final public setPrimary (void)
```

Sets primary key(s). 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::setPwdHashFrom  

**Description**

```php
 setPwdHashFrom (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DbUser::toPdoArray  

**Description**

```php
 toPdoArray (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

