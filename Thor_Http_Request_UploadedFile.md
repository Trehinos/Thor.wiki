# UploadedFile `class`

> **FQN** : `Thor\Http\Request\UploadedFile`  
> **Implements** : [UploadedFileInterface](Thor_Http_Request_UploadedFileInterface)  

  This class can be used to manage files uploaded by an HTML form.

## Summary

### Static methods

* [normalizeFiles](#normalizeFiles)() :  Translate the original $_FILES[field][name] = [...

### Public methods

* [__construct](#__construct)()
* [getStream](#getStream)() :  Retrieve a stream representing the uploaded file...
* [moveTo](#moveTo)() :  Move the uploaded file to a new location...
* [getSize](#getSize)() :  Retrieve the file size...
* [getError](#getError)() :  Retrieve the error associated with the uploaded file...
* [getClientFilename](#getClientFilename)() :  Retrieve the filename sent by the client...
* [getClientMediaType](#getClientMediaType)() :  Retrieve the media type sent by the client...

## Details

### Static methods

#### `normalizeFiles()`
  Translate the original $_FILES[field][name] = [...]  to an $array[name] = UploadedFile(...).

##### Parameters

* `array` `$files`

##### Return type : `array`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [StreamInterface](Thor_Stream_StreamInterface) `$stream`
* `?int` `$size`
* [UploadError](Thor_Http_Request_UploadError) `$errorStatus`
* `?string` `$clientFilename = null`
* `?string` `$clientMediaType = null`

<hr>

#### `getStream()`
  Retrieve a stream representing the uploaded file.  
 This method MUST return a StreamInterface instance, representing the  uploaded file. The purpose of this method is to allow utilizing native PHP  stream functionality to manipulate the file upload, such as  stream_copy_to_stream() (though the result will need to be decorated in a  native PHP stream wrapper to work with such functions).  
 If the moveTo() method has been called previously, this method MUST raise  an exception.

##### Return type : [StreamInterface](Thor_Stream_StreamInterface)

<hr>

#### `moveTo()`
  Move the uploaded file to a new location.  
 Use this method as an alternative to move_uploaded_file(). This method is  guaranteed to work in both SAPI and non-SAPI environments.  Implementations must determine which environment they are in, and use the  appropriate method (move_uploaded_file(), rename(), or a stream  operation) to perform the operation.  
 $targetPath may be an absolute path, or a relative path. If it is a  relative path, resolution should be the same as used by PHP's rename()  function.  
 The original file or stream MUST be removed on completion.  
 If this method is called more than once, any subsequent calls MUST raise  an exception.  
 When used in an SAPI environment where $_FILES is populated, when writing  files via moveTo(), is_uploaded_file() and move_uploaded_file() SHOULD be  used to ensure permissions and upload status are verified correctly.  
 If you wish to move to a stream, use getStream(), as SAPI operations  cannot guarantee writing to stream destinations.

##### Parameters

* `string` `$targetPath`

<hr>

#### `getSize()`
  Retrieve the file size.  
 Implementations SHOULD return the value stored in the "size" key of  the file in the $_FILES array if available, as PHP calculates this based  on the actual size transmitted.

##### Return type : `?int`

<hr>

#### `getError()`
  Retrieve the error associated with the uploaded file.  
 The return value MUST be one of PHP's UPLOAD_ERR_XXX constants.  
 If the file was uploaded successfully, this method MUST return  UPLOAD_ERR_OK.  
 Implementations SHOULD return the value stored in the "error" key of  the file in the $_FILES array.

##### Return type : [UploadError](Thor_Http_Request_UploadError)

<hr>

#### `getClientFilename()`
  Retrieve the filename sent by the client.  
 Do not trust the value returned by this method. A client could send  a malicious filename with the intention to corrupt or hack your  application.  
 Implementations SHOULD return the value stored in the "name" key of  the file in the $_FILES array.

##### Return type : `?string`

<hr>

#### `getClientMediaType()`
  Retrieve the media type sent by the client.  
 Do not trust the value returned by this method. A client could send  a malicious media type with the intention to corrupt or hack your  application.  
 Implementations SHOULD return the value stored in the "type" key of  the file in the $_FILES array.

##### Return type : `?string`

<hr>


