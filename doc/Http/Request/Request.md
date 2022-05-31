# Thor\Http\Request\Request  

Describes a base HTTP Request.

This class is not attended to be instantiated directly in any project.  

## Implements:
Thor\Http\MessageInterface, Thor\Http\Request\RequestInterface

## Extend:

Thor\Http\Message

## Methods

| Name | Description |
|------|-------------|
|[create](#requestcreate)|Creates a new Request with some parameters as optionals.|
|[getMethod](#requestgetmethod)||
|[getRaw](#requestgetraw)|Gets the string corresponding the current request.|
|[getRequestTarget](#requestgetrequesttarget)||
|[getUri](#requestgeturi)||
|[withMethod](#requestwithmethod)||
|[withRequestTarget](#requestwithrequesttarget)||
|[withUri](#requestwithuri)||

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



### Request::create  

**Description**

```php
public static create (\HttpMethod $method, \UriInterface $target, string $data, array $headers, \ProtocolVersion $version)
```

Creates a new Request with some parameters as optionals. 

 

**Parameters**

* `(\HttpMethod) $method`
* `(\UriInterface) $target`
* `(string) $data`
* `(array) $headers`
* `(\ProtocolVersion) $version`

**Return Values**

`static`




<hr />


### Request::getMethod  

**Description**

```php
 getMethod (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Request::getRaw  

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


### Request::getRequestTarget  

**Description**

```php
 getRequestTarget (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Request::getUri  

**Description**

```php
 getUri (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Request::withMethod  

**Description**

```php
 withMethod (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Request::withRequestTarget  

**Description**

```php
 withRequestTarget (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Request::withUri  

**Description**

```php
 withUri (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

