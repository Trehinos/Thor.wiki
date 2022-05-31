# Thor\Http\Request\JsonRequest  

A class too create Json APIs.

## Implements:
Thor\Http\Request\RequestInterface, Thor\Http\MessageInterface

## Extend:

Thor\Http\Request\Request

## Methods

| Name | Description |
|------|-------------|
|[decode](#jsonrequestdecode)|Decodes the specified JSON string to a scalar or an array.|
|[encode](#jsonrequestencode)|Encodes specified data to JSON.|
|[getData](#jsonrequestgetdata)|Get data as a decoded JSON (it can be any scalar or array).|

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\http\request\request.__construct.php) | - |
|create|Creates a new Request with some parameters as optionals.|
| [getBody](https://secure.php.net/manual/en/thor\http\message.getbody.php) | - |
| [getHeader](https://secure.php.net/manual/en/thor\http\message.getheader.php) | - |
| [getHeaderLine](https://secure.php.net/manual/en/thor\http\message.getheaderline.php) | - |
| [getHeaders](https://secure.php.net/manual/en/thor\http\message.getheaders.php) | - |
| [getMethod](https://secure.php.net/manual/en/thor\http\request\request.getmethod.php) | - |
| [getProtocolVersion](https://secure.php.net/manual/en/thor\http\message.getprotocolversion.php) | - |
|getRaw|Gets the string corresponding the current request.|
| [getRequestTarget](https://secure.php.net/manual/en/thor\http\request\request.getrequesttarget.php) | - |
| [getUri](https://secure.php.net/manual/en/thor\http\request\request.geturi.php) | - |
| [hasHeader](https://secure.php.net/manual/en/thor\http\message.hasheader.php) | - |
| [withAddedHeader](https://secure.php.net/manual/en/thor\http\message.withaddedheader.php) | - |
| [withBody](https://secure.php.net/manual/en/thor\http\message.withbody.php) | - |
| [withHeader](https://secure.php.net/manual/en/thor\http\message.withheader.php) | - |
| [withMethod](https://secure.php.net/manual/en/thor\http\request\request.withmethod.php) | - |
| [withProtocolVersion](https://secure.php.net/manual/en/thor\http\message.withprotocolversion.php) | - |
| [withRequestTarget](https://secure.php.net/manual/en/thor\http\request\request.withrequesttarget.php) | - |
| [withUri](https://secure.php.net/manual/en/thor\http\request\request.withuri.php) | - |
| [withoutHeader](https://secure.php.net/manual/en/thor\http\message.withoutheader.php) | - |



### JsonRequest::decode  

**Description**

```php
public static decode (void)
```

Decodes the specified JSON string to a scalar or an array. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\JsonException`


<hr />


### JsonRequest::encode  

**Description**

```php
public static encode (void)
```

Encodes specified data to JSON. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\JsonException`


<hr />


### JsonRequest::getData  

**Description**

```php
public getData (void)
```

Get data as a decoded JSON (it can be any scalar or array). 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\JsonException`


<hr />

