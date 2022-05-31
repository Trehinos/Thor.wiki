# Thor\Database\PdoTable\PdoTable\PdoRowInterface  

Represents a class describing an SQL table.

The class implementing this interface can then be used with CrudHelper or SchemaHelper.

Use PdoRowTrait, AbstractPdoRow or BasePdoRow to implement easily all methods and use with PdoTable\Attributes.  





## Methods

| Name | Description |
|------|-------------|
|[fromPdoArray](#pdorowinterfacefrompdoarray)|This method hydrates the object from the $pdoArray array.|
|[getFormerPrimary](#pdorowinterfacegetformerprimary)||
|[getIndexes](#pdorowinterfacegetindexes)||
|[getPdoColumnsDefinitions](#pdorowinterfacegetpdocolumnsdefinitions)||
|[getPdoTable](#pdorowinterfacegetpdotable)|Gets the PdoTable representing the table information of this PdoRowInterface.|
|[getPrimary](#pdorowinterfacegetprimary)||
|[getPrimaryKeys](#pdorowinterfacegetprimarykeys)||
|[getPrimaryString](#pdorowinterfacegetprimarystring)||
|[reset](#pdorowinterfacereset)|Copy formerPrimary on primary array|
|[toPdoArray](#pdorowinterfacetopdoarray)||




### PdoRowInterface::fromPdoArray  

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


<hr />


### PdoRowInterface::getFormerPrimary  

**Description**

```php
 getFormerPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowInterface::getIndexes  

**Description**

```php
 getIndexes (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowInterface::getPdoColumnsDefinitions  

**Description**

```php
 getPdoColumnsDefinitions (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowInterface::getPdoTable  

**Description**

```php
public static getPdoTable (void)
```

Gets the PdoTable representing the table information of this PdoRowInterface. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowInterface::getPrimary  

**Description**

```php
 getPrimary (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowInterface::getPrimaryKeys  

**Description**

```php
 getPrimaryKeys (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowInterface::getPrimaryString  

**Description**

```php
 getPrimaryString (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowInterface::reset  

**Description**

```php
public reset (void)
```

Copy formerPrimary on primary array 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRowInterface::toPdoArray  

**Description**

```php
 toPdoArray (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

