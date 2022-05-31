# Thor\Web\WebController  

Base controller for web context.



## Extend:

Thor\Http\HttpController

## Methods

| Name | Description |
|------|-------------|
|[addMessage](#webcontrolleraddmessage)||
|[error](#webcontrollererror)||
|[getMessages](#webcontrollergetmessages)||
|[hasMessages](#webcontrollerhasmessages)||
|[twigResponse](#webcontrollertwigresponse)|Returns a Response with twig rendering.|

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\http\httpcontroller.__construct.php) | - |
|attribute|Gets an attribute from the request.|
|cookie|Gets a cookie value.|
|file|Gets an uploaded file from the request.|
|get|Gets a query parameter from the request.|
|getRequest|Gets the request send by the client.|
|getServer|Gets the server which has executed this Controller.|
|header|Gets a header from the request.|
|post|Gets a POST parameter from the request.|
|redirect|Sends a redirect response with an Uri corresponding the route name.|
|server|Gets a SERVER attribute from the request.|



### WebController::addMessage  

**Description**

```php
 addMessage (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### WebController::error  

**Description**

```php
 error (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### WebController::getMessages  

**Description**

```php
 getMessages (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### WebController::hasMessages  

**Description**

```php
 hasMessages (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### WebController::twigResponse  

**Description**

```php
public twigResponse (void)
```

Returns a Response with twig rendering. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\SyntaxError`


`\RuntimeError`


`\LoaderError`


<hr />

