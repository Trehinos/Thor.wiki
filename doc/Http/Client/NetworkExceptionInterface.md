# Thor\Http\Client\NetworkExceptionInterface  

Thrown when the request cannot be completed because of network issues.

There is no response object as this exception is thrown when no response has been received.

Example: the target host name can not be resolved or the connection failed.  

## Implements:
Thor\Http\Client\ClientExceptionInterface, Stringable, Throwable



## Methods

| Name | Description |
|------|-------------|
|[__toString](#networkexceptioninterface__tostring)||
|[getCode](#networkexceptioninterfacegetcode)|Gets the exception code|
|[getFile](#networkexceptioninterfacegetfile)|Gets the file in which the exception was created|
|[getLine](#networkexceptioninterfacegetline)|Gets the line on which the object was instantiated|
|[getMessage](#networkexceptioninterfacegetmessage)|Gets the message|
|[getPrevious](#networkexceptioninterfacegetprevious)|Returns the previous Throwable|
|[getRequest](#networkexceptioninterfacegetrequest)|Returns the request.|
|[getTrace](#networkexceptioninterfacegettrace)|Gets the stack trace|
|[getTraceAsString](#networkexceptioninterfacegettraceasstring)|Gets the stack trace as a string|




### NetworkExceptionInterface::__toString  

**Description**

```php
 __toString (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### NetworkExceptionInterface::getCode  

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


### NetworkExceptionInterface::getFile  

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


### NetworkExceptionInterface::getLine  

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


### NetworkExceptionInterface::getMessage  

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


### NetworkExceptionInterface::getPrevious  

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


### NetworkExceptionInterface::getRequest  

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


### NetworkExceptionInterface::getTrace  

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


### NetworkExceptionInterface::getTraceAsString  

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

