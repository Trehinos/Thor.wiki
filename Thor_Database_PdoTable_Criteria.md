# Criteria `final class`

> **FQN** : `Thor\Database\PdoTable\Criteria`  

  Describes a where SQL statement.

## Summary

### Class constants

* `GLUE_AND` = 'AND'
* `GLUE_OR` = 'OR'

### Public properties

* $criteria `:array`

### Static methods

* [getWhere](#getWhere)() :  Returns a WHERE statement for the specified Criteria...
* [compile](#compile)() :  Static method to generate SQL without a Criteria instantiation...

### Public methods

* [__construct](#__construct)() :  **An example of criteria** :   ['SOCIETY' => 'Xerox', 'OR' => ['EMPLOYEE_I...
* [getSql](#getSql)() :  Get the SQL statement...
* [getParams](#getParams)() :  Returns the parameters of the SQL statement...

## Details

### Static methods

#### `getWhere()`
  Returns a WHERE statement for the specified Criteria.

##### Parameters

* [Criteria](Thor_Database_PdoTable_Criteria) `$criteria`

##### Return type : `string`

<hr>

#### `compile()`
  Static method to generate SQL without a Criteria instantiation.

##### Parameters

* `array` `$criteria`
* `string` `$glue = "AND"`

##### Attributes

* `#[ArrayShape({"sql":"string","params":"array"})]`
##### Return type : `array`

<hr>


### Public methods

#### `__construct()`
  **An example of criteria** :  
 ['SOCIETY' => 'Xerox', 'OR' => ['EMPLOYEE_ID' => [1, 14, 999], 'MANAGER_ID' => 4]]

##### Parameters

* `array` `$criteria = []`
* `string` `$glue = "AND"`

<hr>

#### `getSql()`
  Get the SQL statement. Without "WHERE".

##### Return type : `string`

<hr>

#### `getParams()`
  Returns the parameters of the SQL statement.

##### Return type : `array`

<hr>


