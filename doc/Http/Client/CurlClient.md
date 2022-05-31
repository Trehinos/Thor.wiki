# Thor\Http\Client\CurlClient  

Provides an implementation of ClientInterface to send requests with Curl.

## Implements:
Thor\Http\Client\ClientInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#curlclient__construct)||
|[__destruct](#curlclient__destruct)||
|[execute](#curlclientexecute)|Sends the request to the server.|
|[getCurlHandle](#curlclientgetcurlhandle)|Returns the CurlHandle of this client.|
|[prepare](#curlclientprepare)|Prepares a request to be sent with `execute()`.|
|[sendRequest](#curlclientsendrequest)|Sends the specified request and returns the server's response.|
|[toHeadersLines](#curlclienttoheaderslines)|Transforms a ['Header' => value] array to an array :
 * ['Header: value'] if value is a string,
 * ['Header: value1, value2...'] if value is an array.|




### CurlClient::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### CurlClient::__destruct  

**Description**

```php
 __destruct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### CurlClient::execute  

**Description**

```php
public execute (void)
```

Sends the request to the server. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\ResponseInterface|null`




<hr />


### CurlClient::getCurlHandle  

**Description**

```php
public getCurlHandle (void)
```

Returns the CurlHandle of this client. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\CurlHandle`




<hr />


### CurlClient::prepare  

**Description**

```php
public prepare (\RequestInterface $request)
```

Prepares a request to be sent with `execute()`. 

 

**Parameters**

* `(\RequestInterface) $request`

**Return Values**

`$this`




<hr />


### CurlClient::sendRequest  

**Description**

```php
public sendRequest (\RequestInterface $request)
```

Sends the specified request and returns the server's response. 

 

**Parameters**

* `(\RequestInterface) $request`

**Return Values**

`\ResponseInterface`




<hr />


### CurlClient::toHeadersLines  

**Description**

```php
public static toHeadersLines (array $headers)
```

Transforms a ['Header' => value] array to an array :
 * ['Header: value'] if value is a string,
 * ['Header: value1, value2...'] if value is an array. 

 

**Parameters**

* `(array) $headers`

**Return Values**

`array`




<hr />

