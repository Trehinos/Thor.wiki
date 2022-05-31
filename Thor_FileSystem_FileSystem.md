# FileSystem `final class`

**Namesepace** : `Thor\FileSystem\FileSystem`

Static utilities to control filesystem.

## Static methods

### function isDir()


#### Parameters

* string $name

#### Return type

bool### function deleteIfExists()
Deletes a file if it exists. Do nothing otherwise.

#### Parameters

* string $name

#### Return type

bool### function readable()


#### Parameters

* string $filename

#### Return type

bool### function writable()


#### Parameters

* string $filename

#### Return type

bool### function exists()
Returns if a file exists.

#### Parameters

* string $name

#### Return type

bool### function appendIfExists()
Appends in a file if it exists. Do nothing otherwise (no error thrown).

#### Parameters

* string $name
* string $data

#### Return type

void### function write()
Writes in a file.

#### Parameters

* string $name
* string $data
* bool $append = false

#### Return type

void### function chown()
Sets owner (and group) of a file.

#### Parameters

* string $name
* string $user
* ?string $group = null

#### Return type

bool### function chmod()
Sets a file's permissions.

#### Parameters

* string $name
* int $permissions

#### Return type

bool### function read()
Reads from a file.
Returns null if the file doesn't exist.

#### Parameters

* string $name

#### Return type

?string### function hasPermission()
Returns true if the file as the exact specified permissions.

#### Parameters

* string $name
* int $permission

#### Return type

?bool### function getExtension()
Returns the last part of a (*.{ext}) string.
Returns null if no '.' is found.

#### Parameters

* string $filename

#### Return type

?string### function permissions()
Gets the file's permissions. If the file is not found, returns null. Returns false if an error occurs.

#### Parameters

* string $name

#### Return type

int|false|null### function permissionsString()
Returns a permissions string like in a `ls -la` command.

#### Parameters

* string $name

#### Return type

?string### function permissionsStringFor()


#### Parameters

* int $permission
* int $read
* int $write
* int $exec
* int $special
* string $special_exec
* string $special_notExec

#### Return type

string
## Public methods

### function isDir()


#### Parameters

* string $name

#### Return type

bool### function deleteIfExists()
Deletes a file if it exists. Do nothing otherwise.

#### Parameters

* string $name

#### Return type

bool### function readable()


#### Parameters

* string $filename

#### Return type

bool### function writable()


#### Parameters

* string $filename

#### Return type

bool### function exists()
Returns if a file exists.

#### Parameters

* string $name

#### Return type

bool### function appendIfExists()
Appends in a file if it exists. Do nothing otherwise (no error thrown).

#### Parameters

* string $name
* string $data

#### Return type

void### function write()
Writes in a file.

#### Parameters

* string $name
* string $data
* bool $append = false

#### Return type

void### function chown()
Sets owner (and group) of a file.

#### Parameters

* string $name
* string $user
* ?string $group = null

#### Return type

bool### function chmod()
Sets a file's permissions.

#### Parameters

* string $name
* int $permissions

#### Return type

bool### function read()
Reads from a file.
Returns null if the file doesn't exist.

#### Parameters

* string $name

#### Return type

?string### function hasPermission()
Returns true if the file as the exact specified permissions.

#### Parameters

* string $name
* int $permission

#### Return type

?bool### function getExtension()
Returns the last part of a (*.{ext}) string.
Returns null if no '.' is found.

#### Parameters

* string $filename

#### Return type

?string### function permissions()
Gets the file's permissions. If the file is not found, returns null. Returns false if an error occurs.

#### Parameters

* string $name

#### Return type

int|false|null### function permissionsString()
Returns a permissions string like in a `ls -la` command.

#### Parameters

* string $name

#### Return type

?string
