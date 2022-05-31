# Thor\Http\HttpController  

This abstract class is a base class for every controller of an HttpServer.

It defines shortcuts to access Server and Request objects.  





## Methods

| Name | Description |
|------|-------------|
|[__construct](#httpcontroller__construct)||
|[attribute](#httpcontrollerattribute)|Gets an attribute from the request.|
|[cookie](#httpcontrollercookie)|Gets a cookie value.|
|[file](#httpcontrollerfile)|Gets an uploaded file from the request.|
|[get](#httpcontrollerget)|Gets a query parameter from the request.|
|[getRequest](#httpcontrollergetrequest)|Gets the request send by the client.|
|[getServer](#httpcontrollergetserver)|Gets the server which has executed this Controller.|
|[header](#httpcontrollerheader)|Gets a header from the request.|
|[post](#httpcontrollerpost)|Gets a POST parameter from the request.|
|[redirect](#httpcontrollerredirect)|Sends a redirect response with an Uri corresponding the route name.|
|[server](#httpcontrollerserver)|Gets a SERVER attribute from the request.|




### HttpController::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### HttpController::attribute  

**Description**

```php
public attribute (string $name, mixed|null $default)
```

Gets an attribute from the request. 

 

**Parameters**

* `(string) $name`
* `(mixed|null) $default`

**Return Values**

`mixed`




<hr />


### HttpController::cookie  

**Description**

```php
public cookie (string $name, array|string|null $default)
```

Gets a cookie value. 

 

**Parameters**

* `(string) $name`
* `(array|string|null) $default`

**Return Values**

`array|string|null`




<hr />


### HttpController::file  

**Description**

```php
public file (string $name)
```

Gets an uploaded file from the request. 

 

**Parameters**

* `(string) $name`

**Return Values**

`\UploadedFileInterface|null`




<hr />


### HttpController::get  

**Description**

```php
public get (string $name, array|string|null $default)
```

Gets a query parameter from the request. 

 

**Parameters**

* `(string) $name`
* `(array|string|null) $default`

**Return Values**

`array|string|null`




<hr />


### HttpController::getRequest  

**Description**

```php
public getRequest (void)
```

Gets the request send by the client. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\ServerRequestInterface`




<hr />


### HttpController::getServer  

**Description**

```php
public getServer (void)
```

Gets the server which has executed this Controller. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\HttpServer`




<hr />


### HttpController::header  

**Description**

```php
public header (string $name, array|string|null $default)
```

Gets a header from the request. 

 

**Parameters**

* `(string) $name`
* `(array|string|null) $default`

**Return Values**

`array|string|null`




<hr />


### HttpController::post  

**Description**

```php
public post (string $name, array|string|null $default)
```

Gets a POST parameter from the request. 

 

**Parameters**

* `(string) $name`
* `(array|string|null) $default`

**Return Values**

`array|string|null`




<hr />


### HttpController::redirect  

**Description**

```php
public redirect (string $routeName, array $params, array $query, \HttpStatus $status)
```

Sends a redirect response with an Uri corresponding the route name. 

 

**Parameters**

* `(string) $routeName`
* `(array) $params`
* `(array) $query`
* `(\HttpStatus) $status`
: (default : 302 FOUND)  

**Return Values**

`\ResponseInterface`




<hr />


### HttpController::server  

**Description**

```php
public server (string $name, array|string|null $default)
```

Gets a SERVER attribute from the request. 

 

**Parameters**

* `(string) $name`
* `(array|string|null) $default`

**Return Values**

`array|string|null`




<hr />

