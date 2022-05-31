# PdoRowInterface `interface`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\PdoRowInterface`

Represents a class describing an SQL table.

The class implementing this interface can then be used with CrudHelper or SchemaHelper.

Use PdoRowTrait, AbstractPdoRow or BasePdoRow to implement easily all methods and use with PdoTable\Attributes.

## Static methods

### function getPdoTable()
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type

Thor\Database\PdoTable\PdoTable\Attributes\PdoTable### function getPdoColumnsDefinitions()


#### Return type

array### function getPrimaryKeys()


#### Return type

array### function getIndexes()


#### Return type

array
## Public methods

### function getPdoTable()
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type

Thor\Database\PdoTable\PdoTable\Attributes\PdoTable### function getPdoColumnsDefinitions()


#### Return type

array### function getPrimaryKeys()


#### Return type

array### function getIndexes()


#### Return type

array### function toPdoArray()
PDOStatement::fetch().

#### Return type

array### function fromPdoArray()
This method hydrates the object from the $pdoArray array.

If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* array $pdoArray
* bool $fromDb = false

#### Return type

void### function reset()
Copy formerPrimary on primary array

#### Return type

void### function getPrimary()


#### Return type

array### function getFormerPrimary()


#### Return type

array### function getPrimaryString()


#### Return type

string
