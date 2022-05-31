# AbstractPdoRow `abstract class`

**Namesepace** : `Thor\Database\PdoTable\PdoTable\AbstractPdoRow`

Merges BasePdoRow and HasPublicId.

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

* ?string $public_id = null
* array $primaries = []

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

### function getPublicId : ?string
Gets the public_id of this class.

### function generatePublicId : void
Generates a new GUID formatted public_id..


