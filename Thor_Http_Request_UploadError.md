# UploadError `enum`

> **FQN** : `Thor\Http\Request\UploadError`  
> **Implements** : `UnitEnum`, `BackedEnum`  

  This enumeration lists all possible file upload errors.

## Summary

### Cases

* `NO_ERROR` = 0  
  
* `INI_SIZE` = 1  
  
* `FORM_SIZE` = 2  
  
* `PARTIAL` = 3  
  
* `NO_FILE` = 4  
  
* `NO_TMP_DIR` = 6  
  
* `CANT_WRITE` = 7  
  
* `EXTENSION` = 8  
  
### Public properties

* $name `:string`
* $value `:int`

### Static methods

* [cases](#cases)()
* [from](#from)()
* [tryFrom](#tryFrom)()

### Public methods

* [getErrorMessage](#getErrorMessage)()

## Details

### Static methods

#### `cases()`
##### Return type : `array`

<hr>

#### `from()`
##### Parameters

* `string`|`int` `$value`

##### Return type : `static`

<hr>

#### `tryFrom()`
##### Parameters

* `string`|`int` `$value`

##### Return type : `?static`

<hr>


### Public methods

#### `getErrorMessage()`
##### Return type : `?string`

<hr>


