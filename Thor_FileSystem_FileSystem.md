# FileSystem `final class`

**Namespace** : `Thor\FileSystem\FileSystem`

Static utilities to control filesystem...
## Static methods

* [isDir](#isDir)()
* [deleteIfExists](#deleteIfExists)() : Deletes a file if it exists...
* [readable](#readable)()
* [writable](#writable)()
* [exists](#exists)() : Returns if a file exists...
* [appendIfExists](#appendIfExists)() : Appends in a file if it exists...
* [write](#write)() : Writes in a file...
* [chown](#chown)() : Sets owner (and group) of a file...
* [chmod](#chmod)() : Sets a file's permissions...
* [read](#read)() : Reads from a file...
* [hasPermission](#hasPermission)() : Returns true if the file as the exact specified permissions...
* [getExtension](#getExtension)() : Returns the last part of a (*...
* [permissions](#permissions)() : Gets the file's permissions...
* [permissionsString](#permissionsString)() : Returns a permissions string like in a `ls -la` command...
* [permissionsStringFor](#permissionsStringFor)()

## Public methods

* [isDir](#isDir)()
* [deleteIfExists](#deleteIfExists)() : Deletes a file if it exists...
* [readable](#readable)()
* [writable](#writable)()
* [exists](#exists)() : Returns if a file exists...
* [appendIfExists](#appendIfExists)() : Appends in a file if it exists...
* [write](#write)() : Writes in a file...
* [chown](#chown)() : Sets owner (and group) of a file...
* [chmod](#chmod)() : Sets a file's permissions...
* [read](#read)() : Reads from a file...
* [hasPermission](#hasPermission)() : Returns true if the file as the exact specified permissions...
* [getExtension](#getExtension)() : Returns the last part of a (*...
* [permissions](#permissions)() : Gets the file's permissions...
* [permissionsString](#permissionsString)() : Returns a permissions string like in a `ls -la` command...

## Static methods

### `isDir()`
#### Parameters

* `string $name`

#### Return type : `bool`

<hr>

### `deleteIfExists()`
Deletes a file if it exists. Do nothing otherwise.

#### Parameters

* `string $name`

#### Return type : `bool`

<hr>

### `readable()`
#### Parameters

* `string $filename`

#### Return type : `bool`

<hr>

### `writable()`
#### Parameters

* `string $filename`

#### Return type : `bool`

<hr>

### `exists()`
Returns if a file exists.

#### Parameters

* `string $name`

#### Return type : `bool`

<hr>

### `appendIfExists()`
Appends in a file if it exists. Do nothing otherwise (no error thrown).

#### Parameters

* `string $name`
* `string $data`

<hr>

### `write()`
Writes in a file.

#### Parameters

* `string $name`
* `string $data`
* `bool $append = false`

<hr>

### `chown()`
Sets owner (and group) of a file.

#### Parameters

* `string $name`
* `string $user`
* `?string $group = null`

#### Return type : `bool`

<hr>

### `chmod()`
Sets a file's permissions.

#### Parameters

* `string $name`
* `int $permissions`

#### Return type : `bool`

<hr>

### `read()`
Reads from a file.
Returns null if the file doesn't exist.

#### Parameters

* `string $name`

#### Return type : `?string`

<hr>

### `hasPermission()`
Returns true if the file as the exact specified permissions.

#### Parameters

* `string $name`
* `int $permission`

#### Return type : `?bool`

<hr>

### `getExtension()`
Returns the last part of a (*.{ext}) string.
Returns null if no '.' is found.

#### Parameters

* `string $filename`

#### Return type : `?string`

<hr>

### `permissions()`
Gets the file's permissions. If the file is not found, returns null. Returns false if an error occurs.

#### Parameters

* `string $name`

#### Return type : `int|false|null`

<hr>

### `permissionsString()`
Returns a permissions string like in a `ls -la` command.

#### Parameters

* `string $name`

#### Return type : `?string`

<hr>

### `permissionsStringFor()`
#### Parameters

* `int $permission`
* `int $read`
* `int $write`
* `int $exec`
* `int $special`
* `string $special_exec`
* `string $special_notExec`

#### Return type : `string`

<hr>


## Public methods

### `isDir()`
#### Parameters

* `string $name`

#### Return type : `bool`

<hr>

### `deleteIfExists()`
Deletes a file if it exists. Do nothing otherwise.

#### Parameters

* `string $name`

#### Return type : `bool`

<hr>

### `readable()`
#### Parameters

* `string $filename`

#### Return type : `bool`

<hr>

### `writable()`
#### Parameters

* `string $filename`

#### Return type : `bool`

<hr>

### `exists()`
Returns if a file exists.

#### Parameters

* `string $name`

#### Return type : `bool`

<hr>

### `appendIfExists()`
Appends in a file if it exists. Do nothing otherwise (no error thrown).

#### Parameters

* `string $name`
* `string $data`

<hr>

### `write()`
Writes in a file.

#### Parameters

* `string $name`
* `string $data`
* `bool $append = false`

<hr>

### `chown()`
Sets owner (and group) of a file.

#### Parameters

* `string $name`
* `string $user`
* `?string $group = null`

#### Return type : `bool`

<hr>

### `chmod()`
Sets a file's permissions.

#### Parameters

* `string $name`
* `int $permissions`

#### Return type : `bool`

<hr>

### `read()`
Reads from a file.
Returns null if the file doesn't exist.

#### Parameters

* `string $name`

#### Return type : `?string`

<hr>

### `hasPermission()`
Returns true if the file as the exact specified permissions.

#### Parameters

* `string $name`
* `int $permission`

#### Return type : `?bool`

<hr>

### `getExtension()`
Returns the last part of a (*.{ext}) string.
Returns null if no '.' is found.

#### Parameters

* `string $filename`

#### Return type : `?string`

<hr>

### `permissions()`
Gets the file's permissions. If the file is not found, returns null. Returns false if an error occurs.

#### Parameters

* `string $name`

#### Return type : `int|false|null`

<hr>

### `permissionsString()`
Returns a permissions string like in a `ls -la` command.

#### Parameters

* `string $name`

#### Return type : `?string`

<hr>


