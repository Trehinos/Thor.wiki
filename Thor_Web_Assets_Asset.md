# Asset `class`

> **FQN** : `Thor\Web\Assets\Asset`  
> **Extends** : [Node](Thor_Web_Node)  
> **Implements** : [NodeInterface](Thor_Web_NodeInterface), [AssetInterface](Thor_Web_Assets_AssetInterface)  

## Summary

### Public properties

* $type `:Thor\Web\Assets\AssetType`
* $name `:string`
* $filename `:string`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [__construct](#__construct)()
* [setNode](#setNode)()
* [getContent](#getContent)()
* [getFilename](#getFilename)()
* [getType](#getType)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* [AssetType](Thor_Web_Assets_AssetType) `$type`
* `string` `$name`
* `string` `$filename`
* [UriInterface](Thor_Http_UriInterface) `$uri`
* [StreamInterface](Thor_Stream_StreamInterface) `$file = null`

<hr>

#### `setNode()`
<hr>

#### `getContent()`
##### Return type : `string`

<hr>

#### `getFilename()`
##### Return type : `string`

<hr>

#### `getType()`
##### Return type : [AssetType](Thor_Web_Assets_AssetType)

<hr>


