# Thor\Security\Firewall  

Thor firewall.

## Implements:
Thor\Http\Server\RequestHandlerInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#firewall__construct)||
|[handle](#firewallhandle)||
|[pathIsExcluded](#firewallpathisexcluded)|True if the Request is excluded with its path.|
|[redirect](#firewallredirect)|True if the Request will cause a redirection.|
|[routeIsExcluded](#firewallrouteisexcluded)|True if the matched route of the router is in this firewall's excluded routes.|




### Firewall::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Firewall::handle  

**Description**

```php
 handle (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Firewall::pathIsExcluded  

**Description**

```php
public pathIsExcluded (\ServerRequestInterface $request)
```

True if the Request is excluded with its path. 

 

**Parameters**

* `(\ServerRequestInterface) $request`

**Return Values**

`bool`




<hr />


### Firewall::redirect  

**Description**

```php
public redirect (\ServerRequestInterface $request)
```

True if the Request will cause a redirection. 

 

**Parameters**

* `(\ServerRequestInterface) $request`

**Return Values**

`bool`




<hr />


### Firewall::routeIsExcluded  

**Description**

```php
public routeIsExcluded (void)
```

True if the matched route of the router is in this firewall's excluded routes. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />

