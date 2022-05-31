# Thor\Http\Server\ControllerHandler  

Handles a request by instantiating a controller and sending its response.

## Implements:
Thor\Http\Server\RequestHandlerInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#controllerhandler__construct)||
|[handle](#controllerhandlerhandle)|Instantiate the controller class from the Route given in the constructor and returns its response.|




### ControllerHandler::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### ControllerHandler::handle  

**Description**

```php
public handle (\ServerRequestInterface $request)
```

Instantiate the controller class from the Route given in the constructor and returns its response. 

 

**Parameters**

* `(\ServerRequestInterface) $request`

**Return Values**

`\ResponseInterface`




<hr />

