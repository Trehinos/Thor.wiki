# Thor\Http\Routing\Route  

Describes a route.

This class is intended to recognize a request target and let the RequestHandler known it matches it.  





## Methods

| Name | Description |
|------|-------------|
|[__construct](#route__construct)||
|[getAllowedMethods](#routegetallowedmethods)|Gets the allowed methods names.|
|[getControllerClass](#routegetcontrollerclass)|Gets the class to instantiate when this route matches the request.|
|[getControllerMethod](#routegetcontrollermethod)|Gets the method to execute when this route matches the request.|
|[getFilledParams](#routegetfilledparams)|Gets the route parameters with their values from the matched Request.|
|[getMethod](#routegetmethod)|Gets the HttpMethod(s) which matches this route.|
|[getParameters](#routegetparameters)|Gets the route parameters.|
|[getPath](#routegetpath)|Gets this route's path.|
|[getRouteName](#routegetroutename)|The name of this route.|
|[matches](#routematches)|Returns true if this route matches the specified path.|
|[setControllerClass](#routesetcontrollerclass)|Sets the class to instantiate when this route matches the request.|
|[setControllerMethod](#routesetcontrollermethod)|Sets the method to execute when this route matches the request.|
|[url](#routeurl)|Gets a URL corresponding this route with provided parameters.|




### Route::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Route::getAllowedMethods  

**Description**

```php
public getAllowedMethods (void)
```

Gets the allowed methods names. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string[]`




<hr />


### Route::getControllerClass  

**Description**

```php
public getControllerClass (void)
```

Gets the class to instantiate when this route matches the request. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string|null`




<hr />


### Route::getControllerMethod  

**Description**

```php
public getControllerMethod (void)
```

Gets the method to execute when this route matches the request. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string|null`




<hr />


### Route::getFilledParams  

**Description**

```php
public getFilledParams (void)
```

Gets the route parameters with their values from the matched Request. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### Route::getMethod  

**Description**

```php
public getMethod (void)
```

Gets the HttpMethod(s) which matches this route. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\HttpMethod|\HttpMethod[]`




<hr />


### Route::getParameters  

**Description**

```php
public getParameters (void)
```

Gets the route parameters. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### Route::getPath  

**Description**

```php
public getPath (void)
```

Gets this route's path. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string|null`




<hr />


### Route::getRouteName  

**Description**

```php
public getRouteName (void)
```

The name of this route. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string|null`




<hr />


### Route::matches  

**Description**

```php
public matches (string $pathInfo)
```

Returns true if this route matches the specified path. 

 

**Parameters**

* `(string) $pathInfo`

**Return Values**

`bool`




<hr />


### Route::setControllerClass  

**Description**

```php
public setControllerClass (class-string|null $controllerClass)
```

Sets the class to instantiate when this route matches the request. 

 

**Parameters**

* `(class-string|null) $controllerClass`

**Return Values**

`void`


<hr />


### Route::setControllerMethod  

**Description**

```php
public setControllerMethod (string|null $controllerMethod)
```

Sets the method to execute when this route matches the request. 

 

**Parameters**

* `(string|null) $controllerMethod`

**Return Values**

`void`


<hr />


### Route::url  

**Description**

```php
public url (array $parameters)
```

Gets a URL corresponding this route with provided parameters. 

 

**Parameters**

* `(array) $parameters`

**Return Values**

`string`




<hr />

