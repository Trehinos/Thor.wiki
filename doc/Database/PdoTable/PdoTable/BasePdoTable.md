# Thor\Database\PdoTable\PdoTable\BasePdoTable  

Default implementor of PdoRowInterface.

## Implements:
Thor\Database\PdoTable\PdoTable\PdoRowInterface, Thor\Database\PdoTable\HasId



## Methods

| Name | Description |
|------|-------------|
|[__construct](#basepdotable__construct)||
|[fromPdoArray](#basepdotablefrompdoarray)|This method hydrates the object from the $pdoArray array.|
|[getFormerPrimary](#basepdotablegetformerprimary)||
|[getId](#basepdotablegetid)|Gets the public_id of this class.|
|[getIndexes](#basepdotablegetindexes)||
|[getPdoColumnsDefinitions](#basepdotablegetpdocolumnsdefinitions)||
|[getPdoTable](#basepdotablegetpdotable)|Gets the PdoTable representing the table information of this PdoRowInterface.|
|[getPrimary](#basepdotablegetprimary)||
|[getPrimaryKeys](#basepdotablegetprimarykeys)||
|[getPrimaryString](#basepdotablegetprimarystring)||
|[getTableAttributes](#basepdotablegettableattributes)|Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.|
|[reset](#basepdotablereset)|Sets the PdoRowTrait SQL table row primary key  as synced with the DB|
|[setPrimary](#basepdotablesetprimary)|Sets primary key(s).|
|[toPdoArray](#basepdotabletopdoarray)||




### BasePdoTable::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoTable::fromPdoArray  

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


### BasePdoTable::getFormerPrimary  

**Description**

```php
 getFormerPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoTable::getId  

**Description**

```php
final public getId (void)
```

Gets the public_id of this class. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Exception`


<hr />


### BasePdoTable::getIndexes  

**Description**

```php
 getIndexes (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoTable::getPdoColumnsDefinitions  

**Description**

```php
 getPdoColumnsDefinitions (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoTable::getPdoTable  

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


### BasePdoTable::getPrimary  

**Description**

```php
 getPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoTable::getPrimaryKeys  

**Description**

```php
 getPrimaryKeys (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoTable::getPrimaryString  

**Description**

```php
 getPrimaryString (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoTable::getTableAttributes  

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


### BasePdoTable::reset  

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


### BasePdoTable::setPrimary  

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


### BasePdoTable::toPdoArray  

**Description**

```php
 toPdoArray (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

