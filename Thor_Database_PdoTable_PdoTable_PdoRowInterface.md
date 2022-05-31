# PdoRowInterface `interface`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\PdoRowInterface`

Represents a class describing an SQL table.

The class implementing this interface can then be used with CrudHelper or SchemaHelper.

Use PdoRowTrait, AbstractPdoRow or BasePdoRow to implement easily all methods and use with PdoTable\Attributes.

## Static methods

### function getPdoTable : Thor\Database\PdoTable\PdoTable\Attributes\PdoTable
Gets the PdoTable representing the table information of this PdoRowInterface.

### function getPdoColumnsDefinitions : array


### function getPrimaryKeys : array


### function getIndexes : array



## Public methods

### function getPdoTable : Thor\Database\PdoTable\PdoTable\Attributes\PdoTable
Gets the PdoTable representing the table information of this PdoRowInterface.

### function getPdoColumnsDefinitions : array


### function getPrimaryKeys : array


### function getIndexes : array


### function toPdoArray : array
PDOStatement::fetch().

### function fromPdoArray : void
This method hydrates the object from the $pdoArray array.

If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* array $pdoArray
* bool $fromDb = false

### function reset : void
Copy formerPrimary on primary array

### function getPrimary : array


### function getFormerPrimary : array


### function getPrimaryString : string



