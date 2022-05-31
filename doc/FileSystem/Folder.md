# Thor\FileSystem\Folder  

Static utilities to perform operations on folders.





## Methods

| Name | Description |
|------|-------------|
|[copyTree](#foldercopytree)|Copies the specified path to $dest.|
|[createIfNotExists](#foldercreateifnotexists)|Creates (a) folder(s) recursively if the path does not exist.|
|[fileList](#folderfilelist)||
|[mapFiles](#foldermapfiles)|Performs an operation on each file in the $path folder. Recursively.|
|[removeIfEmpty](#folderremoveifempty)|Removes a folder if it is empty.|
|[removeTree](#folderremovetree)|Removes all elements in the corresponding $path and returns an array of all files effectively deleted.|




### Folder::copyTree  

**Description**

```php
public static copyTree (void)
```

Copies the specified path to $dest. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Folder::createIfNotExists  

**Description**

```php
public static createIfNotExists (void)
```

Creates (a) folder(s) recursively if the path does not exist. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Folder::fileList  

**Description**

```php
 fileList (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Folder::mapFiles  

**Description**

```php
public static mapFiles (void)
```

Performs an operation on each file in the $path folder. Recursively. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Folder::removeIfEmpty  

**Description**

```php
public static removeIfEmpty (void)
```

Removes a folder if it is empty. 

Returns true if the folder is effectively deleted. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Folder::removeTree  

**Description**

```php
public static removeTree (bool $removeFirst)
```

Removes all elements in the corresponding $path and returns an array of all files effectively deleted. 

 

**Parameters**

* `(bool) $removeFirst`
: ignored if $removeDirs is false  

**Return Values**

`void`


<hr />

