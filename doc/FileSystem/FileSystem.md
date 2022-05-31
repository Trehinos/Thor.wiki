# Thor\FileSystem\FileSystem  

Static utilities to control filesystem.





## Methods

| Name | Description |
|------|-------------|
|[appendIfExists](#filesystemappendifexists)|Appends in a file if it exists. Do nothing otherwise (no error thrown).|
|[chmod](#filesystemchmod)|Sets a file's permissions.|
|[chown](#filesystemchown)|Sets owner (and group) of a file.|
|[deleteIfExists](#filesystemdeleteifexists)|Deletes a file if it exists. Do nothing otherwise.|
|[exists](#filesystemexists)|Returns if a file exists.|
|[getExtension](#filesystemgetextension)|Returns the last part of a (*.{ext}) string.|
|[hasPermission](#filesystemhaspermission)|Returns true if the file as the exact specified permissions.|
|[isDir](#filesystemisdir)||
|[permissions](#filesystempermissions)|Gets the file's permissions. If the file is not found, returns null. Returns false if an error occurs.|
|[permissionsString](#filesystempermissionsstring)|Returns a permissions string like in a `ls -la` command.|
|[read](#filesystemread)|Reads from a file.|
|[readable](#filesystemreadable)||
|[writable](#filesystemwritable)||
|[write](#filesystemwrite)|Writes in a file.|




### FileSystem::appendIfExists  

**Description**

```php
public static appendIfExists (void)
```

Appends in a file if it exists. Do nothing otherwise (no error thrown). 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::chmod  

**Description**

```php
public static chmod (void)
```

Sets a file's permissions. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::chown  

**Description**

```php
public static chown (void)
```

Sets owner (and group) of a file. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::deleteIfExists  

**Description**

```php
public static deleteIfExists (void)
```

Deletes a file if it exists. Do nothing otherwise. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::exists  

**Description**

```php
public static exists (void)
```

Returns if a file exists. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::getExtension  

**Description**

```php
public static getExtension (void)
```

Returns the last part of a (*.{ext}) string. 

Returns null if no '.' is found. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::hasPermission  

**Description**

```php
public static hasPermission (void)
```

Returns true if the file as the exact specified permissions. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::isDir  

**Description**

```php
 isDir (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::permissions  

**Description**

```php
public static permissions (void)
```

Gets the file's permissions. If the file is not found, returns null. Returns false if an error occurs. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::permissionsString  

**Description**

```php
public static permissionsString (void)
```

Returns a permissions string like in a `ls -la` command. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::read  

**Description**

```php
public static read (void)
```

Reads from a file. 

Returns null if the file doesn't exist. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::readable  

**Description**

```php
 readable (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::writable  

**Description**

```php
 writable (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### FileSystem::write  

**Description**

```php
public static write (void)
```

Writes in a file. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

