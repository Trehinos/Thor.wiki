# BasePdoTable `abstract class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\BasePdoTable`

Default implementor of PdoRowInterface.

## Static methods

### function getIndexes : array


### function getTableAttributes : array
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

### function getPdoColumnsDefinitions : array


### function getPrimaryKeys : array


### function getPdoTable : Thor\Database\PdoTable\PdoTable\Attributes\PdoTable
Gets the PdoTable representing the table information of this PdoRowInterface.


## Public methods

### function __construct : 


#### Parameters

* ?int $id = null

### function getIndexes : array


### function getTableAttributes : array
Gets all Thor\Database\PdoTable\Attributes\Pdo* attributes.

### function toPdoArray : array
PDOStatement::fetch().

### function getPdoColumnsDefinitions : array


### function getPrimaryKeys : array


### function getPdoTable : Thor\Database\PdoTable\PdoTable\Attributes\PdoTable
Gets the PdoTable representing the table information of this PdoRowInterface.

### function fromPdoArray : void
This method hydrates the object from the $pdoArray array.

If $fromDb is true, this equality MUST be true :  getFormerPrimary() === getPrimary(), after this method.

#### Parameters

* array $pdoArray
* bool $fromDb = false

### function getPrimary : array


### function getFormerPrimary : array


### function reset : void
Sets the PdoRowTrait SQL table row primary key  as synced with the DB

### function getPrimaryString : string


### function setPrimary : void
Sets primary key(s).

#### Parameters

* array $primary

### function getId : ?int
Gets the public_id of this class.


