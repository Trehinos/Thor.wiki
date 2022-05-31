# Thor\Http\Response\Response  

Describes a Response of an HTTP Request.

## Implements:
Thor\Http\MessageInterface, Thor\Http\Response\ResponseInterface

## Extend:

Thor\Http\Message

## Methods

| Name | Description |
|------|-------------|
|[create](#responsecreate)|Creates a new Response with default parameters.|
|[createFromStatus](#responsecreatefromstatus)|Creates a Response from its status.|
|[getRaw](#responsegetraw)|Gets the string corresponding the current request.|
|[getReasonPhrase](#responsegetreasonphrase)||
|[getStatus](#responsegetstatus)||
|[getStatusCode](#responsegetstatuscode)||
|[withStatus](#responsewithstatus)||

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\http\message.__construct.php) | - |
| [getBody](https://secure.php.net/manual/en/thor\http\message.getbody.php) | - |
| [getHeader](https://secure.php.net/manual/en/thor\http\message.getheader.php) | - |
| [getHeaderLine](https://secure.php.net/manual/en/thor\http\message.getheaderline.php) | - |
| [getHeaders](https://secure.php.net/manual/en/thor\http\message.getheaders.php) | - |
| [getProtocolVersion](https://secure.php.net/manual/en/thor\http\message.getprotocolversion.php) | - |
| [hasHeader](https://secure.php.net/manual/en/thor\http\message.hasheader.php) | - |
| [withAddedHeader](https://secure.php.net/manual/en/thor\http\message.withaddedheader.php) | - |
| [withBody](https://secure.php.net/manual/en/thor\http\message.withbody.php) | - |
| [withHeader](https://secure.php.net/manual/en/thor\http\message.withheader.php) | - |
| [withProtocolVersion](https://secure.php.net/manual/en/thor\http\message.withprotocolversion.php) | - |
| [withoutHeader](https://secure.php.net/manual/en/thor\http\message.withoutheader.php) | - |



### Response::create  

**Description**

```php
public static create (string $body, \HttpStatus $status, array $headers, \ProtocolVersion $version)
```

Creates a new Response with default parameters. 

 

**Parameters**

* `(string) $body`
* `(\HttpStatus) $status`
* `(array) $headers`
* `(\ProtocolVersion) $version`

**Return Values**

`static`




<hr />


### Response::createFromStatus  

**Description**

```php
public static createFromStatus (\HttpStatus $status, array $headers, \ProtocolVersion $version)
```

Creates a Response from its status. 

The body will be filled with the reason phrase corresponding the status. 

**Parameters**

* `(\HttpStatus) $status`
* `(array) $headers`
* `(\ProtocolVersion) $version`

**Return Values**

`static`




<hr />


### Response::getRaw  

**Description**

```php
public getRaw (void)
```

Gets the string corresponding the current request. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### Response::getReasonPhrase  

**Description**

```php
 getReasonPhrase (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Response::getStatus  

**Description**

```php
 getStatus (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Response::getStatusCode  

**Description**

```php
 getStatusCode (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Response::withStatus  

**Description**

```php
 withStatus (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

