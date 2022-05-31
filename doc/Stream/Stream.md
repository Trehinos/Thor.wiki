# Thor\Stream\Stream  

Provides an object-oriented style for stream operations.

## Implements:
Thor\Stream\StreamInterface, Stringable



## Methods

| Name | Description |
|------|-------------|
|[__construct](#stream__construct)||
|[__destruct](#stream__destruct)||
|[__toString](#stream__tostring)||
|[close](#streamclose)||
|[copyToStream](#streamcopytostream)|Copy a Stream into another Stream.|
|[copyToString](#streamcopytostring)|Copy the content of the Stream into the returned string.|
|[create](#streamcreate)|Creates a new readable Stream on `php://temp` with specified data.|
|[createFromFile](#streamcreatefromfile)|Opens a file and returns the corresponding Stream.|
|[createFromResource](#streamcreatefromresource)|Creates a new Stream object from resource.|
|[detach](#streamdetach)||
|[eof](#streameof)||
|[getContents](#streamgetcontents)||
|[getMetadata](#streamgetmetadata)||
|[getSize](#streamgetsize)||
|[isReadable](#streamisreadable)||
|[isSeekable](#streamisseekable)||
|[isWritable](#streamiswritable)||
|[openFile](#streamopenfile)|Open a file and returns the resource stream.|
|[read](#streamread)||
|[rewind](#streamrewind)||
|[seek](#streamseek)||
|[tell](#streamtell)||
|[write](#streamwrite)||




### Stream::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::__destruct  

**Description**

```php
 __destruct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::__toString  

**Description**

```php
 __toString (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::close  

**Description**

```php
 close (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::copyToStream  

**Description**

```php
public static copyToStream (\StreamInterface $source, \StreamInterface $dest, int $maxLen, int $bufferSize)
```

Copy a Stream into another Stream. 

 

**Parameters**

* `(\StreamInterface) $source`
* `(\StreamInterface) $dest`
* `(int) $maxLen`
* `(int) $bufferSize`

**Return Values**

`void`




<hr />


### Stream::copyToString  

**Description**

```php
public static copyToString (\StreamInterface $stream, int $maxLen)
```

Copy the content of the Stream into the returned string. 

 

**Parameters**

* `(\StreamInterface) $stream`
* `(int) $maxLen`

**Return Values**

`string`




<hr />


### Stream::create  

**Description**

```php
public static create (string $data)
```

Creates a new readable Stream on `php://temp` with specified data. 

 

**Parameters**

* `(string) $data`

**Return Values**

`static`




<hr />


### Stream::createFromFile  

**Description**

```php
public static createFromFile (string $filename, string $mode)
```

Opens a file and returns the corresponding Stream. 

 

**Parameters**

* `(string) $filename`
* `(string) $mode`

**Return Values**

`static`




<hr />


### Stream::createFromResource  

**Description**

```php
public static createFromResource (resource $resource)
```

Creates a new Stream object from resource. 

 

**Parameters**

* `(resource) $resource`

**Return Values**

`static`




<hr />


### Stream::detach  

**Description**

```php
 detach (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::eof  

**Description**

```php
 eof (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::getContents  

**Description**

```php
 getContents (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::getMetadata  

**Description**

```php
 getMetadata (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::getSize  

**Description**

```php
 getSize (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::isReadable  

**Description**

```php
 isReadable (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::isSeekable  

**Description**

```php
 isSeekable (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::isWritable  

**Description**

```php
 isWritable (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::openFile  

**Description**

```php
public static openFile (string $filename, string $mode)
```

Open a file and returns the resource stream. 

This is a utility function. 

**Parameters**

* `(string) $filename`
* `(string) $mode`

**Return Values**

`resource`




**Throws Exceptions**


`\RuntimeException`


<hr />


### Stream::read  

**Description**

```php
 read (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::rewind  

**Description**

```php
 rewind (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::seek  

**Description**

```php
 seek (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::tell  

**Description**

```php
 tell (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Stream::write  

**Description**

```php
 write (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

