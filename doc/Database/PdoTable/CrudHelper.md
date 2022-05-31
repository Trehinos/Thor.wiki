# Thor\Database\PdoTable\CrudHelper  

Class CrudHelper : SQL CRUD operation requester for PdoRows.

## Implements:
Thor\Database\PdoTable\CrudInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#crudhelper__construct)|CrudHelper constructor.|
|[createMultiple](#crudhelpercreatemultiple)|Creates multiple rows in DB.|
|[createOne](#crudhelpercreateone)|Create one row in DB.|
|[deleteOne](#crudhelperdeleteone)|Delete the corresponding row in DB.|
|[instantiateFromRow](#crudhelperinstantiatefromrow)||
|[listAll](#crudhelperlistall)|List all rows of the entity managed by this Crud.|
|[read](#crudhelperread)|Gets one/some/all column(s) of one row.|
|[readMultipleBy](#crudhelperreadmultipleby)|Gets multiple rows from the specified criteria.|
|[readOne](#crudhelperreadone)|Gets one row from its primary keys.|
|[readOneBy](#crudhelperreadoneby)|Gets one row from the specified criteria.|
|[table](#crudhelpertable)||
|[updateOne](#crudhelperupdateone)|Updates all column of the corresponding row in DB.|




### CrudHelper::__construct  

**Description**

```php
public __construct (class-string<\T> $className)
```

CrudHelper constructor. 

Creates a new CRUD requester to manage PdoRows 

**Parameters**

* `(class-string<\T>) $className`
: which implements PdoRowInterface and use PdoRowTrait trait.  

**Return Values**

`void`


<hr />


### CrudHelper::createMultiple  

**Description**

```php
public createMultiple (\T[] $rows)
```

Creates multiple rows in DB. 

 

**Parameters**

* `(\T[]) $rows`

**Return Values**

`bool`




**Throws Exceptions**


`\Exception`


<hr />


### CrudHelper::createOne  

**Description**

```php
public createOne (\PdoRowInterface|\T $row)
```

Create one row in DB. 

 

**Parameters**

* `(\PdoRowInterface|\T) $row`

**Return Values**

`string`

> primary string/key


**Throws Exceptions**


`\Exception`


<hr />


### CrudHelper::deleteOne  

**Description**

```php
public deleteOne (\T $row)
```

Delete the corresponding row in DB. 

Returns true if the statement has correctly been executed. 

**Parameters**

* `(\T) $row`

**Return Values**

`bool`




<hr />


### CrudHelper::instantiateFromRow  

**Description**

```php
 instantiateFromRow (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### CrudHelper::listAll  

**Description**

```php
public listAll (void)
```

List all rows of the entity managed by this Crud. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\T[]`




<hr />


### CrudHelper::read  

**Description**

```php
public read (\Criteria $criteria, array|string|null $columns)
```

Gets one/some/all column(s) of one row. 

Returns `null` if the row has not been found. 

**Parameters**

* `(\Criteria) $criteria`
* `(array|string|null) $columns`

**Return Values**

`?array`




<hr />


### CrudHelper::readMultipleBy  

**Description**

```php
public readMultipleBy (\Criteria $criteria)
```

Gets multiple rows from the specified criteria. 

 

**Parameters**

* `(\Criteria) $criteria`

**Return Values**

`\T[]`




<hr />


### CrudHelper::readOne  

**Description**

```php
public readOne (array $primaries)
```

Gets one row from its primary keys. 

Returns `null` if the row has not been found. 

**Parameters**

* `(array) $primaries`

**Return Values**

`\T|null`




<hr />


### CrudHelper::readOneBy  

**Description**

```php
public readOneBy (\Criteria $criteria)
```

Gets one row from the specified criteria. 

Returns `null` if the row has not been found. 

**Parameters**

* `(\Criteria) $criteria`

**Return Values**

`\T|null`




<hr />


### CrudHelper::table  

**Description**

```php
 table (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### CrudHelper::updateOne  

**Description**

```php
public updateOne (\T $row)
```

Updates all column of the corresponding row in DB. 

Returns true if the statement has correctly been executed. 

**Parameters**

* `(\T) $row`

**Return Values**

`bool`




<hr />

