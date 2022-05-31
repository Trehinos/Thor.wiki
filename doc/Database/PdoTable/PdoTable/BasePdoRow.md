# Thor\Database\PdoTable\PdoTable\BasePdoRow  

Default implementor of PdoRowInterface.

## Implements:
Thor\Database\PdoTable\PdoTable\PdoRowInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#basepdorow__construct)||
|[fromPdoArray](#basepdorowfrompdoarray)|This method hydrates the object from the $pdoArray array.|
|[getFormerPrimary](#basepdorowgetformerprimary)||
|[getIndexes](#basepdorowgetindexes)||
|[getPdoColumnsDefinitions](#basepdorowgetpdocolumnsdefinitions)||
|[getPdoTable](#basepdorowgetpdotable)|Gets the PdoTable representing the table information of this PdoRowInterface.|
|[getPrimary](#basepdorowgetprimary)||
|[getPrimaryKeys](#basepdorowgetprimarykeys)||
|[getPrimaryString](#basepdorowgetprimarystring)||
|[getTableAttributes](#basepdorowgettableattributes)|Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.|
|[reset](#basepdorowreset)|Sets the PdoRowTrait SQL table row primary key  as synced with the DB|
|[setPrimary](#basepdorowsetprimary)|Sets primary key(s).|
|[toPdoArray](#basepdorowtopdoarray)||




### BasePdoRow::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoRow::fromPdoArray  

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


### BasePdoRow::getFormerPrimary  

**Description**

```php
 getFormerPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoRow::getIndexes  

**Description**

```php
 getIndexes (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoRow::getPdoColumnsDefinitions  

**Description**

```php
 getPdoColumnsDefinitions (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoRow::getPdoTable  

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


### BasePdoRow::getPrimary  

**Description**

```php
 getPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoRow::getPrimaryKeys  

**Description**

```php
 getPrimaryKeys (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoRow::getPrimaryString  

**Description**

```php
 getPrimaryString (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### BasePdoRow::getTableAttributes  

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


### BasePdoRow::reset  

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


### BasePdoRow::setPrimary  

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


### BasePdoRow::toPdoArray  

**Description**

```php
 toPdoArray (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

