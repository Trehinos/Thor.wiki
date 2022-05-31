# FileSystem `final class`

**Namesepace** : `Thor\FileSystem\FileSystem`

Static utilities to control filesystem.

## Static methods

### function isDir : bool


#### Parameters

* string $name

### function deleteIfExists : bool
Deletes a file if it exists. Do nothing otherwise.

#### Parameters

* string $name

### function readable : bool


#### Parameters

* string $filename

### function writable : bool


#### Parameters

* string $filename

### function exists : bool
Returns if a file exists.

#### Parameters

* string $name

### function appendIfExists : void
Appends in a file if it exists. Do nothing otherwise (no error thrown).

#### Parameters

* string $name
* string $data

### function write : void
Writes in a file.

#### Parameters

* string $name
* string $data
* bool $append = false

### function chown : bool
Sets owner (and group) of a file.

#### Parameters

* string $name
* string $user
* ?string $group = null

### function chmod : bool
Sets a file's permissions.

#### Parameters

* string $name
* int $permissions

### function read : ?string
Reads from a file.
Returns null if the file doesn't exist.

#### Parameters

* string $name

### function hasPermission : ?bool
Returns true if the file as the exact specified permissions.

#### Parameters

* string $name
* int $permission

### function getExtension : ?string
Returns the last part of a (*.{ext}) string.
Returns null if no '.' is found.

#### Parameters

* string $filename

### function permissions : int|false|null
Gets the file's permissions. If the file is not found, returns null. Returns false if an error occurs.

#### Parameters

* string $name

### function permissionsString : ?string
Returns a permissions string like in a `ls -la` command.

#### Parameters

* string $name

### function permissionsStringFor : string


#### Parameters

* int $permission
* int $read
* int $write
* int $exec
* int $special
* string $special_exec
* string $special_notExec


## Public methods

### function isDir : bool


#### Parameters

* string $name

### function deleteIfExists : bool
Deletes a file if it exists. Do nothing otherwise.

#### Parameters

* string $name

### function readable : bool


#### Parameters

* string $filename

### function writable : bool


#### Parameters

* string $filename

### function exists : bool
Returns if a file exists.

#### Parameters

* string $name

### function appendIfExists : void
Appends in a file if it exists. Do nothing otherwise (no error thrown).

#### Parameters

* string $name
* string $data

### function write : void
Writes in a file.

#### Parameters

* string $name
* string $data
* bool $append = false

### function chown : bool
Sets owner (and group) of a file.

#### Parameters

* string $name
* string $user
* ?string $group = null

### function chmod : bool
Sets a file's permissions.

#### Parameters

* string $name
* int $permissions

### function read : ?string
Reads from a file.
Returns null if the file doesn't exist.

#### Parameters

* string $name

### function hasPermission : ?bool
Returns true if the file as the exact specified permissions.

#### Parameters

* string $name
* int $permission

### function getExtension : ?string
Returns the last part of a (*.{ext}) string.
Returns null if no '.' is found.

#### Parameters

* string $filename

### function permissions : int|false|null
Gets the file's permissions. If the file is not found, returns null. Returns false if an error occurs.

#### Parameters

* string $name

### function permissionsString : ?string
Returns a permissions string like in a `ls -la` command.

#### Parameters

* string $name


