# AssetType `enum`

> **FQN** : `Thor\Web\Assets\AssetType`  
> **Implements** : `UnitEnum`  

## Summary

### Cases

* `STYLESHEET`  
  
* `JAVASCRIPT`  
  
* `IMAGE_PNG`  
  
* `IMAGE_GIF`  
  
* `IMAGE_BMP`  
  
* `IMAGE_JPEG`  
  
### Public properties

* $name `:string`

### Static methods

* [fromExtension](#fromExtension)()
* [cases](#cases)()

### Public methods

* [getExtension](#getExtension)()
* [getMimeType](#getMimeType)()
* [getHtmlArguments](#getHtmlArguments)()

## Details

### Static methods

#### `fromExtension()`
##### Parameters

* `string` `$type`

##### Return type : `self`

<hr>

#### `cases()`
##### Return type : `array`

<hr>


### Public methods

#### `getExtension()`
##### Return type : `string`

<hr>

#### `getMimeType()`
##### Return type : `string`

<hr>

#### `getHtmlArguments()`
##### Attributes

* `#[ArrayShape({"tag":"string","src":"string","attrs":"array"})]`
##### Return type : `array`

<hr>


