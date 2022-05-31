# Thor\Database\PdoExtension\PdoTransaction  

A PdoRequester with transactions. The queries are only executed at this object destruction or when
commit() is explicitly called.

If $autoTransaction is set to false, it will not perform the queries at destruction but only with commit().

The DBMS MUST be compatible with transactions.  



## Extend:

Thor\Database\PdoExtension\PdoRequester

## Methods

| Name | Description |
|------|-------------|
|[__destruct](#pdotransaction__destruct)||
|[begin](#pdotransactionbegin)|Sends a beginTransaction() to PDO.|
|[commit](#pdotransactioncommit)|Sends a commit() to PDO.|
|[rollback](#pdotransactionrollback)|Sends a rollBack() to PDO.|

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\database\pdoextension\pdorequester.__construct.php) | - |
|execute|Executes a parameterized SQL-query with the PdoHandler.|
|executeMultiple|Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).|
|getPdoHandler|Gets the PdoHandler of this requester.|
|request|Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.|



### PdoTransaction::__destruct  

**Description**

```php
 __destruct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoTransaction::begin  

**Description**

```php
public begin (void)
```

Sends a beginTransaction() to PDO. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoTransaction::commit  

**Description**

```php
public commit (void)
```

Sends a commit() to PDO. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoTransaction::rollback  

**Description**

```php
public rollback (void)
```

Sends a rollBack() to PDO. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

