# DbUser `class`

**Namesepace** : `Thor\Framework\Security\DbUser`

This extension of BaseUser gives a way to have an Identity stored in DB.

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
* string $username = ""
* string $clearPassword = ""
* array $permissions = []
* array $parameters = []
* ?string $public_id = null

### function setUsername : void


#### Parameters

* string $username

### function setPwdHashFrom : void


#### Parameters

* string $clearPassword

### function getIdentifier : string


### function isPassword : bool
Returns true if the specified clear password correspond this user's password.

#### Parameters

* string $clearPassword

### function hasPassword : bool


### function hasPermission : bool


#### Parameters

* string $permission

### function addPermission : void


#### Parameters

* string $permission

### function removePermission : void


#### Parameters

* string $permission

### function getPermissions : array


### function setPermissions : void


#### Parameters

* array $permissions

### function setParameter : void


#### Parameters

* string $key
* mixed $value

### function getParameter : mixed


#### Parameters

* string $key

### function getParameters : array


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


