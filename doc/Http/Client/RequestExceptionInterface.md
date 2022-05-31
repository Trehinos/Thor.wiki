# Thor\Http\Client\RequestExceptionInterface  

Exception for when a request failed.

Examples:
- Request is invalid (e.g. method is missing)
- Runtime request errors (e.g. the body stream is not seekable)  

## Implements:
Thor\Http\Client\ClientExceptionInterface, Stringable, Throwable



## Methods

| Name | Description |
|------|-------------|
|[__toString](#requestexceptioninterface__tostring)||
|[getCode](#requestexceptioninterfacegetcode)|Gets the exception code|
|[getFile](#requestexceptioninterfacegetfile)|Gets the file in which the exception was created|
|[getLine](#requestexceptioninterfacegetline)|Gets the line on which the object was instantiated|
|[getMessage](#requestexceptioninterfacegetmessage)|Gets the message|
|[getPrevious](#requestexceptioninterfacegetprevious)|Returns the previous Throwable|
|[getRequest](#requestexceptioninterfacegetrequest)|Returns the request.|
|[getTrace](#requestexceptioninterfacegettrace)|Gets the stack trace|
|[getTraceAsString](#requestexceptioninterfacegettraceasstring)|Gets the stack trace as a string|




### RequestExceptionInterface::__toString  

**Description**

```php
 __toString (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestExceptionInterface::getCode  

**Description**

```php
 getCode (void)
```

Gets the exception code 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestExceptionInterface::getFile  

**Description**

```php
 getFile (void)
```

Gets the file in which the exception was created 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestExceptionInterface::getLine  

**Description**

```php
 getLine (void)
```

Gets the line on which the object was instantiated 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestExceptionInterface::getMessage  

**Description**

```php
 getMessage (void)
```

Gets the message 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestExceptionInterface::getPrevious  

**Description**

```php
 getPrevious (void)
```

Returns the previous Throwable 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestExceptionInterface::getRequest  

**Description**

```php
public getRequest (void)
```

Returns the request. 

The request object MAY be a different object from the one passed to ClientInterface::sendRequest() 

**Parameters**

`This function has no parameters.`

**Return Values**

`\RequestInterface`




<hr />


### RequestExceptionInterface::getTrace  

**Description**

```php
 getTrace (void)
```

Gets the stack trace 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestExceptionInterface::getTraceAsString  

**Description**

```php
 getTraceAsString (void)
```

Gets the stack trace as a string 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

