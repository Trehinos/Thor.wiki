# DbUser `class`

**Namesepace** : `Thor\Framework\Security\DbUser`

This extension of BaseUser gives a way to have an Identity stored in DB.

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
* string $username = ""
* string $clearPassword = ""
* array $permissions = []
* array $parameters = []
* ?string $public_id = null

#### Return type

### function setUsername()


#### Parameters

* string $username

#### Return type

void### function setPwdHashFrom()


#### Parameters

* string $clearPassword

#### Return type

void### function getIdentifier()


#### Return type

string### function isPassword()
Returns true if the specified clear password correspond this user's password.

#### Parameters

* string $clearPassword

#### Return type

bool### function hasPassword()


#### Return type

bool### function hasPermission()


#### Parameters

* string $permission

#### Return type

bool### function addPermission()


#### Parameters

* string $permission

#### Return type

void### function removePermission()


#### Parameters

* string $permission

#### Return type

void### function getPermissions()


#### Return type

array### function setPermissions()


#### Parameters

* array $permissions

#### Return type

void### function setParameter()


#### Parameters

* string $key
* mixed $value

#### Return type

void### function getParameter()


#### Parameters

* string $key

#### Return type

mixed### function getParameters()


#### Return type

array### function getIndexes()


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

void### function getPublicId()
Gets the public_id of this class.

#### Return type

?string### function generatePublicId()
Generates a new GUID formatted public_id..

#### Return type

void
