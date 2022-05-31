# Thor\Stream\StreamInterface  

Describes a data stream.

Typically, an instance will wrap a PHP stream; this interface provides
a wrapper around the most common operations, including serialization of
the entire stream to a string.  

## Implements:
Stringable



## Methods

| Name | Description |
|------|-------------|
|[__toString](#streaminterface__tostring)|Reads all data from the stream into a string, from the beginning to end.|
|[close](#streaminterfaceclose)|Closes the stream and any underlying resources.|
|[detach](#streaminterfacedetach)|Separates any underlying resources from the stream.|
|[eof](#streaminterfaceeof)|Returns true if the stream is at the end of the stream.|
|[getContents](#streaminterfacegetcontents)|Returns the remaining contents in a string|
|[getMetadata](#streaminterfacegetmetadata)|Get stream metadata as an associative array or retrieve a specific key.|
|[getSize](#streaminterfacegetsize)|Get the size of the stream if known.|
|[isReadable](#streaminterfaceisreadable)|Returns whether or not the stream is readable.|
|[isSeekable](#streaminterfaceisseekable)|Returns whether or not the stream is seekable.|
|[isWritable](#streaminterfaceiswritable)|Returns whether or not the stream is writable.|
|[read](#streaminterfaceread)|Read data from the stream.|
|[rewind](#streaminterfacerewind)|Seek to the beginning of the stream.|
|[seek](#streaminterfaceseek)|Seek to a position in the stream.|
|[tell](#streaminterfacetell)|Returns the current position of the file read/write pointer|
|[write](#streaminterfacewrite)|Write data to the stream.|




### StreamInterface::__toString  

**Description**

```php
public __toString (void)
```

Reads all data from the stream into a string, from the beginning to end. 

This method MUST attempt to seek to the beginning of the stream before  
reading data and read the stream until the end is reached.  
  
Warning: This could attempt to load a large amount of data into memory.  
  
This method MUST NOT raise an exception in order to conform with PHP's  
string casting operations. 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### StreamInterface::close  

**Description**

```php
public close (void)
```

Closes the stream and any underlying resources. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`




<hr />


### StreamInterface::detach  

**Description**

```php
public detach (void)
```

Separates any underlying resources from the stream. 

After the stream has been detached, the stream is in an unusable state. 

**Parameters**

`This function has no parameters.`

**Return Values**

`resource|null`

> Underlying PHP stream, if any


<hr />


### StreamInterface::eof  

**Description**

```php
public eof (void)
```

Returns true if the stream is at the end of the stream. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### StreamInterface::getContents  

**Description**

```php
public getContents (void)
```

Returns the remaining contents in a string 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




**Throws Exceptions**


`\RuntimeException`
> if unable to read or an error occurs while  
reading.

<hr />


### StreamInterface::getMetadata  

**Description**

```php
public getMetadata (?string $key)
```

Get stream metadata as an associative array or retrieve a specific key. 

The keys returned are identical to the keys returned from PHP's  
stream_get_meta_data() function. 

**Parameters**

* `(?string) $key`
: Specific metadata to retrieve.  

**Return Values**

`mixed`

> Returns an associative array if no key is  
provided. Returns a specific key value if a key is provided and the  
value is found, or null if the key is not found.


<hr />


### StreamInterface::getSize  

**Description**

```php
public getSize (void)
```

Get the size of the stream if known. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`int|null`

> Returns the size in bytes if known, or null if unknown.


<hr />


### StreamInterface::isReadable  

**Description**

```php
public isReadable (void)
```

Returns whether or not the stream is readable. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### StreamInterface::isSeekable  

**Description**

```php
public isSeekable (void)
```

Returns whether or not the stream is seekable. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### StreamInterface::isWritable  

**Description**

```php
public isWritable (void)
```

Returns whether or not the stream is writable. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### StreamInterface::read  

**Description**

```php
public read (int $length)
```

Read data from the stream. 

 

**Parameters**

* `(int) $length`
: Read up to $length bytes from the object and return  
them. Fewer than $length bytes may be returned if underlying stream  
call returns fewer bytes.  

**Return Values**

`string`

> Returns the data read from the stream, or an empty string  
if no bytes are available.


**Throws Exceptions**


`\RuntimeException`
> if an error occurs.

<hr />


### StreamInterface::rewind  

**Description**

```php
public rewind (void)
```

Seek to the beginning of the stream. 

If the stream is not seekable, this method will raise an exception;  
otherwise, it will perform a seek(0). 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\RuntimeException`
> on failure.

<hr />


### StreamInterface::seek  

**Description**

```php
public seek (int $offset, int $whence)
```

Seek to a position in the stream. 

 

**Parameters**

* `(int) $offset`
: Stream offset  
* `(int) $whence`
: Specifies how the cursor position will be calculated  
based on the seek offset. Valid values are identical to the built-in  
PHP $whence values for `fseek()`.  SEEK_SET: Set position equal to  
offset bytes SEEK_CUR: Set position to current location plus offset  
SEEK_END: Set position to end-of-stream plus offset.  

**Return Values**

`void`


**Throws Exceptions**


`\RuntimeException`
> on failure.

<hr />


### StreamInterface::tell  

**Description**

```php
public tell (void)
```

Returns the current position of the file read/write pointer 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`int`

> Position of the file pointer


**Throws Exceptions**


`\RuntimeException`
> on error.

<hr />


### StreamInterface::write  

**Description**

```php
public write (string $string)
```

Write data to the stream. 

 

**Parameters**

* `(string) $string`
: The string that is to be written.  

**Return Values**

`int`

> Returns the number of bytes written to the stream.


**Throws Exceptions**


`\RuntimeException`
> on failure.

<hr />

