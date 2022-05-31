# BasePdoTable `abstract class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\BasePdoTable`

Default implementor of PdoRowInterface.

## Static methods

### function getIndexes()


#### Return type

array### function getTableAttributes()
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

#### Return type

array### function getPdoColumnsDefinitions()


#### Return type

array### function getPrimaryKeys()


#### Return type

array### function getPdoTable()
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type

Thor\Database\PdoTable\PdoTable\Attributes\PdoTable
## Public methods

### function __construct()


#### Parameters

* ?int $id = null

#### Return type

### function getIndexes()


#### Return type

array### function getTableAttributes()
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

#### Return type

array### function toPdoArray()
PDOStatement::fetch().

#### Return type

array### function getPdoColumnsDefinitions()


#### Return type

array### function getPrimaryKeys()


#### Return type

array### function getPdoTable()
Gets the PdoTable representing the table information of this PdoRowInterface.

#### Return type

Thor\Database\PdoTable\PdoTable\Attributes\PdoTable### function fromPdoArray()
This method hydrates the object from the $pdoArray array.

If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* array $pdoArray
* bool $fromDb = false

#### Return type

void### function getPrimary()


#### Return type

array### function getFormerPrimary()


#### Return type

array### function reset()
Sets the PdoRowTrait SQL table row primary key  as synced with the DB

#### Return type

void### function getPrimaryString()


#### Return type

string### function setPrimary()
Sets primary key(s).

#### Parameters

* array $primary

#### Return type

void### function getId()
Gets the public_id of this class.

#### Return type

?int
