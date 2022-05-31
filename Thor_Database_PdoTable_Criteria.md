# Criteria `final class`

**Namespace** : `Thor\Database\PdoTable\Criteria`

Describes a where SQL statement...
## Static methods

* [getWhere](#getWhere)() : Returns a WHERE statement for the specified Criteria...
* [compile](#compile)() : Static method to generate SQL without a Criteria instantiation...
* [parseValue](#parseValue)()

## Public methods

* [__construct](#__construct)() : ...
* [getWhere](#getWhere)() : Returns a WHERE statement for the specified Criteria...
* [getSql](#getSql)() : Get the SQL statement...
* [compile](#compile)() : Static method to generate SQL without a Criteria instantiation...
* [getParams](#getParams)() : Returns the parameters of the SQL statement...

## Static methods

### `getWhere()`
Returns a WHERE statement for the specified Criteria.

#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`

#### Return type : `string`

<hr>

### `compile()`
Static method to generate SQL without a Criteria instantiation.

#### Parameters

* `array $criteria`
* `string $glue = "AND"`

#### Return type : `array`

<hr>

### `parseValue()`
#### Parameters

* `?string $value`

#### Return type : `array`

<hr>


## Public methods

### `__construct()`
**An example of criteria** :

['SOCIETY' => 'Xerox', 'OR' => ['EMPLOYEE_ID' => [1, 14, 999], 'MANAGER_ID' => 4]]

#### Parameters

* `array $criteria = []`
* `string $glue = "AND"`

<hr>

### `getWhere()`
Returns a WHERE statement for the specified Criteria.

#### Parameters

* `Thor\Database\PdoTable\Criteria $criteria`

#### Return type : `string`

<hr>

### `getSql()`
Get the SQL statement. Without "WHERE".

#### Return type : `string`

<hr>

### `compile()`
Static method to generate SQL without a Criteria instantiation.

#### Parameters

* `array $criteria`
* `string $glue = "AND"`

#### Return type : `array`

<hr>

### `getParams()`
Returns the parameters of the SQL statement.

#### Return type : `array`

<hr>


## Public properties

### `criteria:array`

