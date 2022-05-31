# Thor\Database\PdoExtension\PdoRequester  

Defines a class which performs SQL queries on a PDO connection wrapped in a PdoHandler.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#pdorequester__construct)||
|[execute](#pdorequesterexecute)|Executes a parameterized SQL-query with the PdoHandler.|
|[executeMultiple](#pdorequesterexecutemultiple)|Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters).|
|[getPdoHandler](#pdorequestergetpdohandler)|Gets the PdoHandler of this requester.|
|[request](#pdorequesterrequest)|Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object.|




### PdoRequester::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRequester::execute  

**Description**

```php
public execute (string $sql, array $parameters)
```

Executes a parameterized SQL-query with the PdoHandler. 

 

**Parameters**

* `(string) $sql`
* `(array) $parameters`

**Return Values**

`bool`




<hr />


### PdoRequester::executeMultiple  

**Description**

```php
public executeMultiple (string $sql, array[] $parameters, bool $continueIfError)
```

Executes a parameterized SQL-query with the PdoHandler multiple times (one time for each array in $parameters). 

 

**Parameters**

* `(string) $sql`
* `(array[]) $parameters`
* `(bool) $continueIfError`

**Return Values**

`bool`




<hr />


### PdoRequester::getPdoHandler  

**Description**

```php
final public getPdoHandler (void)
```

Gets the PdoHandler of this requester. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoRequester::request  

**Description**

```php
public request (string $sql, array $parameters)
```

Executes a parameterized SQL-query with the PdoHandler and returns the result as a PDOStatement object. 

 

**Parameters**

* `(string) $sql`
* `(array) $parameters`

**Return Values**

`\PDOStatement`




<hr />

