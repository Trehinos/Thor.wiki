# Criteria `final class`

**Namesepace** : `Thor\Database\PdoTable\Criteria`

Describes a where SQL statement.

## Static methods

* [getWhere](#getWhere)() : Returns a WHERE statement for the specified Criteria.

* [compile](#compile)() : Static method to generate SQL without a Criteria instantiation.    
    
'fieldName' =>  ''  -> DIRECT VALUE    
    
'fieldName' => []  -> IN    
    
'and' => [[], []]    
    
'or' => [[], []]

* [parseValue](#parseValue)() : 


## Public methods

* [__construct](#__construct)() : **An example of criteria** :    
    
['SOCIETY' => 'Xerox', 'OR' => ['EMPLOYEE_ID' => [1, 14, 999], 'MANAGER_ID' => 4]]    
    
    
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

* [getWhere](#getWhere)() : Returns a WHERE statement for the specified Criteria.

* [getSql](#getSql)() : Get the SQL statement. Without "WHERE".

* [compile](#compile)() : Static method to generate SQL without a Criteria instantiation.    
    
'fieldName' =>  ''  -> DIRECT VALUE    
    
'fieldName' => []  -> IN    
    
'and' => [[], []]    
    
'or' => [[], []]

* [getParams](#getParams)() : Returns the parameters of the SQL statement.


## Static methods

### getWhere()
Returns a WHERE statement for the specified Criteria.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

#### Return type

string

### compile()
Static method to generate SQL without a Criteria instantiation.    
    
'fieldName' =>  ''  -> DIRECT VALUE    
    
'fieldName' => []  -> IN    
    
'and' => [[], []]    
    
'or' => [[], []]

#### Parameters

* array $criteria
* string $glue = "AND"

#### Return type

array

### parseValue()


#### Parameters

* ?string $value

#### Return type

array


## Public methods

### __construct()
**An example of criteria** :    
    
['SOCIETY' => 'Xerox', 'OR' => ['EMPLOYEE_ID' => [1, 14, 999], 'MANAGER_ID' => 4]]    
    
    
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

#### Parameters

* array $criteria = []
* string $glue = "AND"

#### Return type



### getWhere()
Returns a WHERE statement for the specified Criteria.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

#### Return type

string

### getSql()
Get the SQL statement. Without "WHERE".

#### Return type

string

### compile()
Static method to generate SQL without a Criteria instantiation.    
    
'fieldName' =>  ''  -> DIRECT VALUE    
    
'fieldName' => []  -> IN    
    
'and' => [[], []]    
    
'or' => [[], []]

#### Parameters

* array $criteria
* string $glue = "AND"

#### Return type

array

### getParams()
Returns the parameters of the SQL statement.

#### Return type

array


## Public properties

### criteria:array

