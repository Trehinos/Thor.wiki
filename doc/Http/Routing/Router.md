# Thor\Http\Routing\Router  

Describes a router.

This class hold an array of routes which can match a Request.  





## Methods

| Name | Description |
|------|-------------|
|[__construct](#router__construct)||
|[getErrorRoute](#routergeterrorroute)|Returns the route which matches the request if the HttpMethod is invalid. Null otherwise.|
|[getMatchedRouteName](#routergetmatchedroutename)|To be called after `$router->matches(...)`.|
|[getRoute](#routergetroute)|Gets a route from its name.|
|[getRoutes](#routergetroutes)|Gets all the routes of this Router.|
|[getUrl](#routergeturl)||
|[match](#routermatch)|Returns the route corresponding the specified RequestInterface.|




### Router::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Router::getErrorRoute  

**Description**

```php
public getErrorRoute (void)
```

Returns the route which matches the request if the HttpMethod is invalid. Null otherwise. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Route|null`




<hr />


### Router::getMatchedRouteName  

**Description**

```php
public getMatchedRouteName (void)
```

To be called after `$router->matches(...)`. 

Returns the matched route name or null if none matched. 

**Parameters**

`This function has no parameters.`

**Return Values**

`string|null`




<hr />


### Router::getRoute  

**Description**

```php
public getRoute (string $name)
```

Gets a route from its name. 

 

**Parameters**

* `(string) $name`

**Return Values**

`\Route|null`




<hr />


### Router::getRoutes  

**Description**

```php
public getRoutes (void)
```

Gets all the routes of this Router. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### Router::getUrl  

**Description**

```php
 getUrl (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Router::match  

**Description**

```php
public match (\RequestInterface $request, string $prefix)
```

Returns the route corresponding the specified RequestInterface. 

Returns `false` if the HttpMethod is invalid.  
The route will be retrievable from outside context with `$router->errorRoute`.  
  
Returns `null` if no Route was found for this request.  
In this case, `$router->errorRoute` stays null. 

**Parameters**

* `(\RequestInterface) $request`
* `(string) $prefix`

**Return Values**

`\Route|false|null`




<hr />

