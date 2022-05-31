# Criteria `final class`

**Namesepace** : `Thor\Database\PdoTable\Criteria`

Describes a where SQL statement.

## Static methods

### function getWhere : string
Returns a WHERE statement for the specified Criteria.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

### function compile : array
Static method to generate SQL without a Criteria instantiation.

'fieldName' =>  ''  -> DIRECT VALUE

'fieldName' => []  -> IN

'and' => [[], []]

'or' => [[], []]

#### Parameters

* array $criteria
* string $glue = "AND"

### function parseValue : array


#### Parameters

* ?string $value


## Public methods

### function __construct : 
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

### function getWhere : string
Returns a WHERE statement for the specified Criteria.

#### Parameters

* Thor\Database\PdoTable\Criteria $criteria

### function getSql : string
Get the SQL statement. Without "WHERE".

### function compile : array
Static method to generate SQL without a Criteria instantiation.

'fieldName' =>  ''  -> DIRECT VALUE

'fieldName' => []  -> IN

'and' => [[], []]

'or' => [[], []]

#### Parameters

* array $criteria
* string $glue = "AND"

### function getParams : array
Returns the parameters of the SQL statement.


## Public properties

### criteria:array

