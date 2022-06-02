# HttpClient `abstract class`

> **FQN** : `Thor\Http\Client\HttpClient`  
> **Implements** : [ClientInterface](Thor_Http_Client_ClientInterface)  

## Summary

### Public methods

* [__construct](#__construct)()
* [operation](#operation)()
* [getAuthenticationToken](#getAuthenticationToken)()
* [sendRequest](#sendRequest)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* [CurlClient](Thor_Http_Client_CurlClient) `$curl`
* `string` `$baseUrl`

<hr>

#### `operation()`
##### Parameters

* [HttpMethod](Thor_Http_Request_HttpMethod) `$method`
* `string` `$operation`
* `array` `$queryParameters = []`
* `array`|`string`|`null` `$data = null`
* [Headers](Thor_Web_Headers) `$headers = (...)`
* `bool` `$isJson = true`
* `bool` `$isAuthenticated = false`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `getAuthenticationToken()`
##### Return type : `?string`

<hr>

#### `sendRequest()`
##### Parameters

* [RequestInterface](Thor_Http_Request_RequestInterface) `$request`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


