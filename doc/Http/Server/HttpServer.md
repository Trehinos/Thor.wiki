# Thor\Http\Server\HttpServer  

Handles a ServerRequestInterface and send a ResponseInterface.

## Implements:
Thor\Http\Server\RequestHandlerInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#httpserver__construct)||
|[generateUrl](#httpservergenerateurl)|Generates an Uri from the routeName.|
|[getHandler](#httpservergethandler)|Gets the handler from $name in this server's PdoCollection.|
|[getLanguage](#httpservergetlanguage)|Gets the dictionary of the server.|
|[getPdos](#httpservergetpdos)|Gets the PdoCollection.|
|[getRequest](#httpservergetrequest)|Gets the served request.|
|[getRequester](#httpservergetrequester)|Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection.|
|[getRouter](#httpservergetrouter)|Gets the router of this server.|
|[getSecurity](#httpservergetsecurity)|Returns the security context of the server.|
|[handle](#httpserverhandle)||
|[redirect](#httpserverredirect)|Returns a redirect Response depending on the routeName.|
|[redirectTo](#httpserverredirectto)|Returns a redirect Response to the specified Uri.|
|[setSecurity](#httpserversetsecurity)|Sets the security context of the server.|




### HttpServer::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### HttpServer::generateUrl  

**Description**

```php
public generateUrl (string $routeName, array $params, array $query)
```

Generates an Uri from the routeName. 

 

**Parameters**

* `(string) $routeName`
* `(array) $params`
* `(array) $query`

**Return Values**

`\UriInterface`




<hr />


### HttpServer::getHandler  

**Description**

```php
public getHandler (string $name)
```

Gets the handler from $name in this server's PdoCollection. 

If no PdoHandler is found, returns `null`. 

**Parameters**

* `(string) $name`

**Return Values**

`\PdoRequester|null`




<hr />


### HttpServer::getLanguage  

**Description**

```php
public getLanguage (void)
```

Gets the dictionary of the server. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### HttpServer::getPdos  

**Description**

```php
public getPdos (void)
```

Gets the PdoCollection. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\PdoCollection`




<hr />


### HttpServer::getRequest  

**Description**

```php
public getRequest (void)
```

Gets the served request. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\ServerRequestInterface|null`




<hr />


### HttpServer::getRequester  

**Description**

```php
public getRequester (string $name)
```

Gets a new PdoRequester corresponding the handler $name in this server's PdoCollection. 

If no PdoHandler is found, returns `null`. 

**Parameters**

* `(string) $name`

**Return Values**

`\PdoRequester|null`




<hr />


### HttpServer::getRouter  

**Description**

```php
public getRouter (void)
```

Gets the router of this server. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Router`




<hr />


### HttpServer::getSecurity  

**Description**

```php
public getSecurity (void)
```

Returns the security context of the server. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\SecurityInterface|null`




<hr />


### HttpServer::handle  

**Description**

```php
 handle (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### HttpServer::redirect  

**Description**

```php
public redirect (string $routeName, array $params, array $query, \HttpStatus $status)
```

Returns a redirect Response depending on the routeName. 

 

**Parameters**

* `(string) $routeName`
* `(array) $params`
* `(array) $query`
* `(\HttpStatus) $status`

**Return Values**

`\ResponseInterface`




<hr />


### HttpServer::redirectTo  

**Description**

```php
public redirectTo (\UriInterface $uri, \HttpStatus $status)
```

Returns a redirect Response to the specified Uri. 

 

**Parameters**

* `(\UriInterface) $uri`
* `(\HttpStatus) $status`

**Return Values**

`\ResponseInterface`




<hr />


### HttpServer::setSecurity  

**Description**

```php
public setSecurity (void)
```

Sets the security context of the server. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

