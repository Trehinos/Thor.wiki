# Thor\Http\Request\UploadedFile  

This class can be used to manage files uploaded by an HTML form.

## Implements:
Thor\Http\Request\UploadedFileInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#uploadedfile__construct)||
|[getClientFilename](#uploadedfilegetclientfilename)||
|[getClientMediaType](#uploadedfilegetclientmediatype)||
|[getError](#uploadedfilegeterror)||
|[getSize](#uploadedfilegetsize)||
|[getStream](#uploadedfilegetstream)||
|[moveTo](#uploadedfilemoveto)||
|[normalizeFiles](#uploadedfilenormalizefiles)|Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...).|




### UploadedFile::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UploadedFile::getClientFilename  

**Description**

```php
 getClientFilename (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UploadedFile::getClientMediaType  

**Description**

```php
 getClientMediaType (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UploadedFile::getError  

**Description**

```php
 getError (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UploadedFile::getSize  

**Description**

```php
 getSize (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UploadedFile::getStream  

**Description**

```php
 getStream (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UploadedFile::moveTo  

**Description**

```php
 moveTo (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UploadedFile::normalizeFiles  

**Description**

```php
public static normalizeFiles (array $files)
```

Translate the original $_FILES[field][name] = [...]
to an $array[name] = UploadedFile(...). 

 

**Parameters**

* `(array) $files`

**Return Values**

`array`




<hr />

