# Folder `final class`

**Namesepace** : `Thor\FileSystem\Folder`

Static utilities to perform operations on folders.

## Static methods

* [removeTree](#removeTree)() : Removes all elements in the corresponding $path and returns an array of all files effectively deleted.

* [isSpecial](#isSpecial)() : 

* [copyTree](#copyTree)() : Copies the specified path to $dest.

* [mapFiles](#mapFiles)() : Performs an operation on each file in the $path folder. Recursively.

* [createIfNotExists](#createIfNotExists)() : Creates (a) folder(s) recursively if the path does not exist.

* [fileList](#fileList)() : 

* [removeIfEmpty](#removeIfEmpty)() : Removes a folder if it is empty.  
  Returns true if the folder is effectively deleted.


## Public methods

* [removeTree](#removeTree)() : Removes all elements in the corresponding $path and returns an array of all files effectively deleted.

* [copyTree](#copyTree)() : Copies the specified path to $dest.

* [mapFiles](#mapFiles)() : Performs an operation on each file in the $path folder. Recursively.

* [createIfNotExists](#createIfNotExists)() : Creates (a) folder(s) recursively if the path does not exist.

* [fileList](#fileList)() : 

* [removeIfEmpty](#removeIfEmpty)() : Removes a folder if it is empty.  
  Returns true if the folder is effectively deleted.


## Static methods

### `removeTree()`
Removes all elements in the corresponding $path and returns an array of all files effectively deleted.

#### Parameters

* `string $path`
* `string|false $mask = false`
* `bool $removeDirs = true`
* `bool $removeFirst = true`
* `?callable $removeCondition = null`

#### Return type : `array`

### `isSpecial()`


#### Parameters

* `string $file`

#### Return type : `bool`

### `copyTree()`
Copies the specified path to $dest.

#### Parameters

* `string $path`
* `string $dest`

#### Return type : `void`

### `mapFiles()`
Performs an operation on each file in the $path folder. Recursively.

#### Parameters

* `string $path`
* `callable $mappedFunction`
* `mixed $functionArguments = ""`

#### Return type : `void`

### `createIfNotExists()`
Creates (a) folder(s) recursively if the path does not exist.

#### Parameters

* `string $name`
* `int $permissions = 511`
* `?string $user = null`

#### Return type : `void`

### `fileList()`


#### Parameters

* `string $path`

#### Return type : `array`

### `removeIfEmpty()`
Removes a folder if it is empty.  
  Returns true if the folder is effectively deleted.

#### Parameters

* `string $name`

#### Return type : `bool`


## Public methods

### `removeTree()`
Removes all elements in the corresponding $path and returns an array of all files effectively deleted.

#### Parameters

* `string $path`
* `string|false $mask = false`
* `bool $removeDirs = true`
* `bool $removeFirst = true`
* `?callable $removeCondition = null`

#### Return type : `array`

### `copyTree()`
Copies the specified path to $dest.

#### Parameters

* `string $path`
* `string $dest`

#### Return type : `void`

### `mapFiles()`
Performs an operation on each file in the $path folder. Recursively.

#### Parameters

* `string $path`
* `callable $mappedFunction`
* `mixed $functionArguments = ""`

#### Return type : `void`

### `createIfNotExists()`
Creates (a) folder(s) recursively if the path does not exist.

#### Parameters

* `string $name`
* `int $permissions = 511`
* `?string $user = null`

#### Return type : `void`

### `fileList()`


#### Parameters

* `string $path`

#### Return type : `array`

### `removeIfEmpty()`
Removes a folder if it is empty.  
  Returns true if the folder is effectively deleted.

#### Parameters

* `string $name`

#### Return type : `bool`


