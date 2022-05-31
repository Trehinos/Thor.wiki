# Thor\Database\PdoTable\PdoTable\PdoRowTrait  

Trait PdoRowTrait: implements PdoRowInterface with Pdo Attributes.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#pdorowtrait__construct)||
|[fromPdoArray](#pdorowtraitfrompdoarray)|This method hydrates the object from the $pdoArray array.|
|[getFormerPrimary](#pdorowtraitgetformerprimary)||
|[getIndexes](#pdorowtraitgetindexes)||
|[getPdoColumnsDefinitions](#pdorowtraitgetpdocolumnsdefinitions)||
|[getPdoTable](#pdorowtraitgetpdotable)|Gets the PdoTable representing the table information of this PdoRowInterface.|
|[getPrimary](#pdorowtraitgetprimary)||
|[getPrimaryKeys](#pdorowtraitgetprimarykeys)||
|[getPrimaryString](#pdorowtraitgetprimarystring)||
|[getTableAttributes](#pdorowtraitgettableattributes)|Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.|
|[reset](#pdorowtraitreset)|Sets the PdoRowTrait SQL table row primary key  as synced with the DB|
|[setPrimary](#pdorowtraitsetprimary)|Sets primary key(s).|
|[toPdoArray](#pdorowtraittopdoarray)||




### PdoRowTrait::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowTrait::fromPdoArray  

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


### PdoRowTrait::getFormerPrimary  

**Description**

```php
 getFormerPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowTrait::getIndexes  

**Description**

```php
 getIndexes (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowTrait::getPdoColumnsDefinitions  

**Description**

```php
 getPdoColumnsDefinitions (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowTrait::getPdoTable  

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


### PdoRowTrait::getPrimary  

**Description**

```php
 getPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowTrait::getPrimaryKeys  

**Description**

```php
 getPrimaryKeys (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowTrait::getPrimaryString  

**Description**

```php
 getPrimaryString (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowTrait::getTableAttributes  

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


### PdoRowTrait::reset  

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


### PdoRowTrait::setPrimary  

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


### PdoRowTrait::toPdoArray  

**Description**

```php
 toPdoArray (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

