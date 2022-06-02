# JsonRequest `class`

> **FQN** : `Thor\Http\Request\JsonRequest`  
> **Extends** : [Request](Thor_Http_Request_Request)  
> **Implements** : [RequestInterface](Thor_Http_Request_RequestInterface), [MessageInterface](Thor_Http_MessageInterface)  

  A class too create Json APIs.

## Summary

### Static methods

* [encode](#encode)() :  Encodes specified data to JSON...
* [decode](#decode)() :  Decodes the specified JSON string to a scalar or an array...

### Public methods

* [__construct](#__construct)()
* [getData](#getData)() :  Get data as a decoded JSON (it can be any scalar or array)...

## Details

### Static methods

#### `encode()`
  Encodes specified data to JSON.

##### Parameters

* `mixed` `$data`

##### Return type : `string`

<hr>

#### `decode()`
  Decodes the specified JSON string to a scalar or an array.

##### Parameters

* `string` `$json`

##### Return type : `array`|`string`|`int`|`float`|`bool`|`null`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [HttpMethod](Thor_Http_Request_HttpMethod) `$method`
* `string` `$target`
* `mixed` `$data = null`
* `array` `$headers = []`
* [ProtocolVersion](Thor_Http_ProtocolVersion) `$version = (...)`

<hr>

#### `getData()`
  Get data as a decoded JSON (it can be any scalar or array).

##### Return type : `array`|`string`|`int`|`float`|`bool`|`null`

<hr>


