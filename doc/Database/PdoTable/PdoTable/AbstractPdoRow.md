# Thor\Database\PdoTable\PdoTable\AbstractPdoRow  

Merges BasePdoRow and HasPublicId.

## Implements:
Thor\Database\PdoTable\PdoTable\PdoRowInterface, Thor\Database\PdoTable\HasPublicId

## Extend:

Thor\Database\PdoTable\PdoTable\BasePdoRow

## Methods

| Name | Description |
|------|-------------|
|[generatePublicId](#abstractpdorowgeneratepublicid)|Generates a new GUID formatted public_id.|
|[getPublicId](#abstractpdorowgetpublicid)|Gets the public_id of this class.|

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\database\pdotable\pdotable\basepdorow.__construct.php) | - |
|fromPdoArray|This method hydrates the object from the $pdoArray array.|
| [getFormerPrimary](https://secure.php.net/manual/en/thor\database\pdotable\pdotable\basepdorow.getformerprimary.php) | - |
| [getIndexes](https://secure.php.net/manual/en/thor\database\pdotable\pdotable\basepdorow.getindexes.php) | - |
| [getPdoColumnsDefinitions](https://secure.php.net/manual/en/thor\database\pdotable\pdotable\basepdorow.getpdocolumnsdefinitions.php) | - |
|getPdoTable|Gets the PdoTable representing the table information of this PdoRowInterface.|
| [getPrimary](https://secure.php.net/manual/en/thor\database\pdotable\pdotable\basepdorow.getprimary.php) | - |
| [getPrimaryKeys](https://secure.php.net/manual/en/thor\database\pdotable\pdotable\basepdorow.getprimarykeys.php) | - |
| [getPrimaryString](https://secure.php.net/manual/en/thor\database\pdotable\pdotable\basepdorow.getprimarystring.php) | - |
|getTableAttributes|Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.|
|reset|Sets the PdoRowTrait SQL table row primary key  as synced with the DB|
|setPrimary|Sets primary key(s).|
| [toPdoArray](https://secure.php.net/manual/en/thor\database\pdotable\pdotable\basepdorow.topdoarray.php) | - |



### AbstractPdoRow::generatePublicId  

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


### AbstractPdoRow::getPublicId  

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

