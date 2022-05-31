# Folder `final class`

**Namesepace** : `Thor\FileSystem\Folder`

Static utilities to perform operations on folders.

## Static methods

### function removeTree : array
Removes all elements in the corresponding $path and returns an array of all files effectively deleted.

#### Parameters

* string $path
* string|false $mask = false
* bool $removeDirs = true
* bool $removeFirst = true
* ?callable $removeCondition = null

### function isSpecial : bool


#### Parameters

* string $file

### function copyTree : void
Copies the specified path to $dest.

#### Parameters

* string $path
* string $dest

### function mapFiles : void
Performs an operation on each file in the $path folder. Recursively.

#### Parameters

* string $path
* callable $mappedFunction
* mixed $functionArguments = ""

### function createIfNotExists : void
Creates (a) folder(s) recursively if the path does not exist.

#### Parameters

* string $name
* int $permissions = 511
* ?string $user = null

### function fileList : array


#### Parameters

* string $path

### function removeIfEmpty : bool
Removes a folder if it is empty.

Returns true if the folder is effectively deleted.

#### Parameters

* string $name


## Public methods

### function removeTree : array
Removes all elements in the corresponding $path and returns an array of all files effectively deleted.

#### Parameters

* string $path
* string|false $mask = false
* bool $removeDirs = true
* bool $removeFirst = true
* ?callable $removeCondition = null

### function copyTree : void
Copies the specified path to $dest.

#### Parameters

* string $path
* string $dest

### function mapFiles : void
Performs an operation on each file in the $path folder. Recursively.

#### Parameters

* string $path
* callable $mappedFunction
* mixed $functionArguments = ""

### function createIfNotExists : void
Creates (a) folder(s) recursively if the path does not exist.

#### Parameters

* string $name
* int $permissions = 511
* ?string $user = null

### function fileList : array


#### Parameters

* string $path

### function removeIfEmpty : bool
Removes a folder if it is empty.

Returns true if the folder is effectively deleted.

#### Parameters

* string $name


