# Thor\Database\PdoTable\Criteria  

Describes a where SQL statement.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#criteria__construct)|**An example of criteria** :|
|[compile](#criteriacompile)|Static method to generate SQL without a Criteria instantiation.|
|[getParams](#criteriagetparams)|Returns the parameters of the SQL statement.|
|[getSql](#criteriagetsql)|Get the SQL statement. Without "WHERE".|
|[getWhere](#criteriagetwhere)|Returns a WHERE statement for the specified Criteria.|




### Criteria::__construct  

**Description**

```php
public __construct (array $criteria)
```

**An example of criteria** : 

['SOCIETY' => 'Xerox', 'OR' => ['EMPLOYEE_ID' => [1, 14, 999], 'MANAGER_ID' => 4]] 

**Parameters**

* `(array) $criteria`
: criteria in the form of :  
  
 'fieldName' => value  -> DIRECT VALUE  
  
 'fieldName' => []  -> IN  
  
 'and' => [[], []]  
  
 'or' => [[], []]  
  
value can be prefixed by one of these operators :  
  
=, !=, <>, >=, <=, >, <  
  
% (LIKE '%value%')  
  
!% (NOT LIKE '%value%')  
  
%* (LIKE '%value')  
  
*% (LIKE 'value%')  
  
if value === null, it will be 'IS NULL' in the SQL statement.  
  
if value === '!', it will be 'IS NOT NULL' in the SQL statement.  
  
if is_array(value), it will generate an IN statement.  
  
Write '=operator' to test the equality with one of these special operators.  

**Return Values**

`void`


<hr />


### Criteria::compile  

**Description**

```php
public static compile (array $criteria)
```

Static method to generate SQL without a Criteria instantiation. 

 

**Parameters**

* `(array) $criteria`
: 'fieldName' =>  ''  -> DIRECT VALUE  
  
'fieldName' => []  -> IN  
  
'and' => [[], []]  
  
'or' => [[], []]  

**Return Values**

`void`


<hr />


### Criteria::getParams  

**Description**

```php
public getParams (void)
```

Returns the parameters of the SQL statement. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Criteria::getSql  

**Description**

```php
public getSql (void)
```

Get the SQL statement. Without "WHERE". 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Criteria::getWhere  

**Description**

```php
public static getWhere (void)
```

Returns a WHERE statement for the specified Criteria. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`

> SQL with 'WHERE' if there is any criteria or ''.


<hr />

