# Thor\Http\Server\MiddlewareInterface  

Participant in processing a server request and response.

An HTTP middleware component participates in processing an HTTP message:
by acting on the request, generating the response, or forwarding the
request to a subsequent middleware and possibly acting on its response.  





## Methods

| Name | Description |
|------|-------------|
|[process](#middlewareinterfaceprocess)|Process an incoming server request.|




### MiddlewareInterface::process  

**Description**

```php
public process (void)
```

Process an incoming server request. 

Processes an incoming server request in order to produce a response.  
If unable to produce the response itself, it may delegate to the provided  
request handler to do so. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

