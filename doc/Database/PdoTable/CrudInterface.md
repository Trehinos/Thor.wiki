# Thor\Database\PdoTable\CrudInterface  

Class CrudHelper : SQL CRUD operation requester for PdoRows.





## Methods

| Name | Description |
|------|-------------|
|[createMultiple](#crudinterfacecreatemultiple)|Creates multiple rows in DB.|
|[createOne](#crudinterfacecreateone)|Create one row in DB.|
|[deleteOne](#crudinterfacedeleteone)|Delete the corresponding row in DB.|
|[listAll](#crudinterfacelistall)|List all rows of the entity managed by this Crud.|
|[read](#crudinterfaceread)|Gets one/some/all column(s) of one row.|
|[readMultipleBy](#crudinterfacereadmultipleby)|Gets multiple rows from the specified criteria.|
|[readOne](#crudinterfacereadone)|Gets one row from its primary keys.|
|[readOneBy](#crudinterfacereadoneby)|Gets one row from the specified criteria.|
|[table](#crudinterfacetable)|Gets the table name.|
|[updateOne](#crudinterfaceupdateone)|Updates all column of the corresponding row in DB.|




### CrudInterface::createMultiple  

**Description**

```php
public createMultiple (\T[] $rows)
```

Creates multiple rows in DB. 

 

**Parameters**

* `(\T[]) $rows`

**Return Values**

`bool`




<hr />


### CrudInterface::createOne  

**Description**

```php
public createOne (\T $row)
```

Create one row in DB. 

 

**Parameters**

* `(\T) $row`

**Return Values**

`string`

> primary string/key


<hr />


### CrudInterface::deleteOne  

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


### CrudInterface::listAll  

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


### CrudInterface::read  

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


### CrudInterface::readMultipleBy  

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


### CrudInterface::readOne  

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


### CrudInterface::readOneBy  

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


### CrudInterface::table  

**Description**

```php
public table (void)
```

Gets the table name. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### CrudInterface::updateOne  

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

